# Avoiding Data Loss when Serializing Component Data: The Data Patching Issue

<a id="source-the-data-patching-issue"></a>

Components change a great deal over the course of development. You add, drop, rename, and alter member variables, which in turn shifts how the component is serialized. Whenever serialization is affected by such a change, a version converter function can transform the older data so it keeps functioning against the updated object state.

**Note**
A version converter function operates only if a whole class is handed to it.

That said, certain situations leave no complete class on hand. Take data patches inside slice files: they capture the delta between a pair of serializable objects. Such a patch can be as little as a single serialized value or span entire classes. Whenever they lack a class's full set of information, the contents of a data patch cannot be passed through a version converter function. As a result, once a component's serialization is altered, any data patches held in nested slices that target those components stop being valid and cannot be salvaged.

Below is an illustration of a version change that might trigger data loss. It begins with a minimal component carrying just enough data to be reflected. An integer ranging from 1 to 100 stands in for the current blend state.

```
// Blend Component (V1)
class BlendComponent : public Component
{
public:
    AZ_TYPE_INFO(BlendComponent , "{ED986571-2B3D-4E22-A2D8-F74A29A730DE}");
    static void Reflect(ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<SerializeContext*>(context))
        {
            serializeContext->Class<BlendComponent>()
                ->Version(1)
                ->Field("BlendState", &BlendComponent::m_blendState);
        }
    }
private:
    // A value from 1 to 100 representing the blend state
    int m_blendState;
};
```

Later in development, someone decides the blend component needs finer resolution. The integer therefore becomes a floating point value valid between 0.0f and 1.0f to hold the current blend state. Because many assets were already saved using the original integer, a version converter gets added to handle this upgrade on its own.

```
// Blend Component (V2)
class BlendComponent : public Component
{
public:
    AZ_TYPE_INFO(BlendComponent , "{ED986571-2B3D-4E22-A2D8-F74A29A730DE}");
    static void Reflect(ReflectContext* context)
    {
        if (auto serializeContext = azrtti_cast<SerializeContext*>(context))
        {
            serializeContext->Class<BlendComponent>()
                ->Version(2, BlendComponent::VersionUpgrader)
                ///// SERIALIZATION OF THE FIELD HASN'T CHANGED /////
                ->Field("BlendState", &BlendComponent::m_blendState);
        }
    }
 
    ///// ONLY WORKS WITH A CLASS ELEMENT REPRESENTING THE ENTIRE BLEND COMPONENT TYPE /////
    bool VersionUpgrader(SerializeContext& context, DataElementNode& classElement)
    {
        if(version < 2)
        {
            int oldBlendValue;
            int oldBlendIndex = classElement.FindElement(AZ_CRC("BlendState"));
            if(oldBlendIndex != -1)
            {
                if(classElement.GetSubElement(oldBlendIndex).GetData(oldBlendValue))
                {
                    float newBlendValue = float(oldBlendValue) / 100.0f;
                    classElement.RemoveElement(oldBlendIndex);
                    classElement.AddElementWithData(context, "BlendState", newBlendValue);
                }
            }
             
             
        }
    }
private:
    // A value from 1 to 100 representing the blend state
    ///// CHANGED FROM INT TO FLOAT /////
    float m_blendState;
};
```

This automatic upgrade behaves perfectly while loading any slices and levels that hold entities carrying old BlendComponents. Each earlier version is silently adjusted to make proper use of the new floating point representation. The trouble is that the conversion function has no effect once data patches enter the picture. Since a data patch carries no representation of the full BlendComponent class, the version converter has nothing to act on for the lone value the patch stores. The serializer, in fact, has no means of detecting that the integral value handed to it is stale. From here behavior is undefined and may end in a crash or, occasionally, lost or corrupted data.

The sequence below traces the chain of events capable of producing that loss or corruption.

**An example sequence of events**


Prerequisites: [owning section or bus context](serialization-data-safety-through-version-1-22.md).
