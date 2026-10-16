# Providing Your Own Interpolation Logic for the Transform Component

<a id="source-implementing-interpolation-logic-in-c"></a>

After that, revise `AzToolsFramework:: TransformComponent ::Reflect` along the lines of the example below.

```
 namespace AzToolsFramework
    {
        void TransformComponent::Reflect(AZ::ReflectContext* context)
        {
            // Reflect data for script, serialization, editing.
            if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
            {
...
 
                        DataElement(AZ::Edit::UIHandlers::ComboBox, &TransformComponent::m_interpolatePosition,
                            "Position Interpolation", "Enable local interpolation of position.")->
                        EnumAttribute(AzFramework::InterpolationMode::NoInterpolation, "None")->
                        EnumAttribute(AzFramework::InterpolationMode::LinearInterpolation, "Linear")->
                        EnumAttribute(AzFramework::InterpolationMode::MyInterpolation, "My Mode")->           // <--- NEW CONTENT
 
...
                }
            }
        }
    }
```

### Implementing Interpolation Logic in C++

Now that your new option exists in Lumberyard Editor, you can write the code behind it.

The `AzToolsFramework:: TransformComponent` is just the component the editor relies on to build its game-component counterpart, `AzFramework:: TransformComponent`. Take a look at the `TransformComponent` class source below. It points out where the interpolation samples are stored and where the interpolated value is computed. The code resides in the file `dev\Code\Framework\AzFramework\AzFramework\Components\TransformComponent.h`.

```
namespace AzFramework
{
    class TransformComponent
        : public AZ::Component
        , public AZ::TransformBus::Handler
        , public AZ::TransformNotificationBus::Handler
        , public AZ::EntityBus::Handler
        , public AZ::TickBus::Handler
        , private AZ::TransformHierarchyInformationBus::Handler
        , public NetBindable
    {
...
 
    private:
 
...
        void CreateTranslationSample();
        void CreateRotationSample();
 
        AZStd::unique_ptr<Sample<AZ::Vector3>>    m_netTargetTranslation; // <--- Sample<> is the base templated class for all interpolation logic.
        AZStd::unique_ptr<Sample<AZ::Quaternion>> m_netTargetRotation;
        AZ::Vector3 m_netTargetScale;
...
    };
}   // namespace AZ
```

For all interpolation logic, `Sample<>` is the abstract base class. Note that it's kept generic so it can handle either vectors for position or quaternions for rotation. The `Sample` class source below comes from the file `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](adding-your-interpolation-mode-to-the-lumberyard-editor-ui.md).
