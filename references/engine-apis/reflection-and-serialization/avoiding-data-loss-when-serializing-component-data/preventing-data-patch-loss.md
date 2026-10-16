# Avoiding Data Loss when Serializing Component Data: The Data Patching Issue — 1., How to Avoid Data Loss

<a id="source-how-to-avoid-data-loss"></a>

1. BlendComponent Version 1 is created.

1. A content creator makes "Slice A," which includes an entity with BlendComponent Version 1 on it.

1. A content creator instantiates Slice A and changes the Blend Value field in the Blend Component.

1. The creator now selects Slice A, and possibly other entities, and creates a new nested slice, "Slice B."

1. Slice B now contains a *data patch*, which points to the Blend Value field in Slice A and contains an integer.

1. The BlendComponent is updated to Version 2. Blend Value is now stored as a float.

1. A content creator instantiates Slice B. This results in undefined behavior.

### How to Avoid Data Loss

To steer clear of data loss and stability problems in Lumberyard v1.22 and earlier, we suggest this three-step routine:

1. Leave existing serialization fields untouched. When a change can't be avoided, introduce a fresh field instead. Doing so keeps older data patches from possibly triggering crashes and lets old assets keep loading. As you write a version converter, hold on to the old field rather than deleting it. Simply read from the old field and create a new one.

1. Within your component's Init function, run the conversion once more over the old data. Should the outcome not match what sits in the new field, that value must have originated from a data patch, and you're free to swap it in.

1. Carry every change made to the new field's value back across to the old field. This stops the Init function from clobbering any later edits to the new field's value during loading.

**Note**
When keeping the two values synchronized in step 3 isn't feasible, the only remaining safeguard after you've carried out steps 1 and 2 is to load and re-save every slice holding the versioned component, then strip out the Init function and the old field.

The sample that follows walks through these protective steps by reworking the earlier version 2 of the **BlendComponent **.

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
                ->Field("BlendState", &BlendComponent::m_blendState)
                ///// REFLECT THE NEW FIELD AND THE OLD FIELD /////
                ->Field("NewBlendState", &BlendComponent::m_floatBlendState);
        }
    }
 
 
    void Init() override
    {
        ///// MIGRATE DATA PATCHES TO NEW DATA HERE /////
        float newBlendState = float(m_blendState) / 100.0f;
        if(newBlendState != m_floatBlendState)
        {
            m_floatBlendState = newBlendState;
        }
    }
 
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
                    ///// NO LONGER REMOVE THE OLD DATA /////
                    classElement.AddElementWithData(context, "NewBlendState", newBlendValue);
                }
            }
        }
    }
private:
    // A value from 1 to 100 representing the blend state
    ///// ADD A NEW FIELD RATHER THAN REPLACING THE OLD ONE /////
    int m_blendState;
    float m_floatBlendState;
};
```


Prerequisites: [owning section or bus context](serialization-data-safety-through-version-1-22.md), [complete section setup and conditions](the-data-patching-issue.md).
