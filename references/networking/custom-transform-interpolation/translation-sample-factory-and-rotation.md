# Providing Your Own Interpolation Logic for the Transform Component

<a id="source-rotation-interpolation"></a>

```
void AzFramework::TransformComponent::CreateTranslationSample()
{
    switch(m_interpolatePosition)
    {
    case InterpolationMode::MyInterpolation:                                                // <--- NEW CONTENT
        m_netTargetTranslation = AZStd::make_unique<MyInterpolatedSample<AZ::Vector3>>();   // <--- NEW CONTENT
        break;                                                                              // <--- NEW CONTENT
    case InterpolationMode::LinearInterpolation:
        m_netTargetTranslation = AZStd::make_unique<LinearlyInterpolatedSample<AZ::Vector3>>();
        break;
    case InterpolationMode::NoInterpolation:
    default:
        m_netTargetTranslation = AZStd::make_unique<UninterpolatedSample<AZ::Vector3>>();
        break;
    }
}
```

And that's all there is to it. You can now choose your new option in the Entity Inspector, and your custom interpolation logic takes over.

### Rotation Interpolation

The example above covered supplying your own position interpolation. Rotation interpolation works much the same way, save for a few small differences:
+ You need to supply a template implementation of `MyInterpolationSample<Quaternion>`.
+ You need to write comparable code in `AzFramework:: TransformComponent:: CreateRotationSample()` rather than in `::CreateTranslationSample()`.
+ Where the interpolation options live, the `AzToolsFramework:: TransformComponent` keeps a separate definition for rotation interpolation.

Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](editor-interpolation-reflection.md).
