# Providing Your Own Interpolation Logic for the Transform Component: Adding Your Interpolation Mode to the Lumberyard Editor UI

<a id="source-adding-your-interpolation-mode-to-the-lumberyard-editor-ui"></a>

A good place to begin is the editor's user interface for the Transform component, specifically its interpolation options. The Transform component's **None** and **Linear** interpolation options, as they appear in the Entity Inspector, are shown in the image below.

Watching how those options are wired up in the code will help you see what you'll need to change to add options of your own.

Those **None** and **Linear** interpolation options in the Entity Inspector originate from the serialization in `AzToolsFramework:: TransformComponent:: Reflect`, the editor's variant of `TransformComponent`.

The related source code below can be found in the file `dev\Code\Framework\AzToolsFramework\AzToolsFramework\ToolsComponents\TransformComponent.cpp`.

```
    namespace AzToolsFramework
    {
        void TransformComponent::Reflect(AZ::ReflectContext* context)
        {
            // Reflect data for script, serialization, editing.
            if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
            {
...
                if (AZ::EditContext* ptrEdit = serializeContext->GetEditContext())
                {
                    ptrEdit->Class<TransformComponent>("Transform", "Controls the placement of the entity in the world in 3d")->
...
                    ClassElement(AZ::Edit::ClassElements::Group, "Network Sync")->
                        Attribute(AZ::Edit::Attributes::AutoExpand, true)->
 
                        DataElement(AZ::Edit::UIHandlers::Default, &TransformComponent::m_netSyncEnabled, "Sync to replicas", "Sync to network replicas.")->
                        DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolatePosition,
                            "Position Interpolation", "Enable local interpolation of position.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear")->
 
                        DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolateRotation,
                            "Rotation Interpolation", "Enable local interpolation of rotation.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear");
 
...
                }
            }
...
        }
    }
```

A single line of code resembling the one below puts these options into Lumberyard Editor. It holds an enum value plus a string name for that value that surfaces in the editor. The reflection code that handles the position and rotation options looks much the same.

```
EnumAttribute(AzFramework::InterpolationMode::NoInterpolation,"None")->
```

`AzFramework:: InterpolationMode:: NoInterpolation` is an enum value out of the `AzFramework` namespace. The related source code lives in the file `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.

```
namespace AzFramework
{
    /**
    * Behavior types for smoothing of transform between network updates.
    */
    enum class InterpolationMode : AZ::u32
    {
        NoInterpolation,
        LinearInterpolation,
    };
}
```

Taking this as a model, you can introduce an enum value of your own. The example below names it `MyInterpolation`.

```
namespace AzFramework
{
    /**
    * Behavior types for smoothing of transform between network updates.
    */
    enum class InterpolationMode : AZ::u32
    {
        NoInterpolation,
        LinearInterpolation,
        MyInterpolation,          // <--- NEW CONTENT
    };
}
```


Prerequisites: [owning section or bus context](overview.md).
