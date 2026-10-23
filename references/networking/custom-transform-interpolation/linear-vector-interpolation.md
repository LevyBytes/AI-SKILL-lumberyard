# Providing Your Own Interpolation Logic for the Transform Component: Implementing Interpolation Logic in C++ - namespace AzFramework



```
namespace AzFramework
{
    template<typename T>
    class LinearlyInterpolatedSample;
 
    template<>
    class LinearlyInterpolatedSample<AZ::Vector3> final
        : public Sample<AZ::Vector3>
    {
    public:
        AZ::Vector3 GetInterpolatedValue(TimeType time) override final
        {
            AZ::Vector3 interpolatedValue = m_previousValue;
            if (m_targetTimestamp != 0)
            {
                if (m_targetTimestamp <= m_previousTimestamp || m_targetTimestamp <= time)
                {
                    interpolatedValue = m_targetValue;
                }
                else if (time > m_previousTimestamp)
                {
                    float t = float(time - m_previousTimestamp) / float(m_targetTimestamp - m_previousTimestamp);
 
                    // lerp translation
                    AZ::Vector3 deltaPos = t * (m_targetValue - m_previousValue);
                    interpolatedValue = m_previousValue + deltaPos;
 
                    AZ_Assert(interpolatedValue.IsFinite(), "interpolatedValue is not finite!");
                }
            }
 
            SetPreviousValue(interpolatedValue, time);
            return interpolatedValue;
        }
    };
}
```

Below is an example of a finished implementation, `MyInterpolatedSample`, that interpolates vectors for position only.

```
namespace AzFramework
{
    template<typename T>
    class MyInterpolatedSample;
 
    template<>
    class MyInterpolatedSample<AZ::Vector3> final
        : public Sample<AZ::Vector3>
    {
        ...
    }
}
```

The last thing to do is let `TransformComponent` select your class implementation, which you handle in the switch case statement inside `AzFramework:: TransformComponent:: CreateTranslationSample()`. That source code is in the file `dev\Code\Framework\AzFramework\AzFramework\Components\TransformComponent.cpp`.

```
void AzFramework::TransformComponent::CreateTranslationSample()
{
    switch(m_interpolatePosition)
    {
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

Add another case statement for your enum option. That option spins up an instance of your `MyInterpolationSample` class.


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](editor-interpolation-reflection.md).
