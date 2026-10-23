# Providing Your Own Interpolation Logic for the Transform Component: Implementing Interpolation Logic in C++ - namespace AzFramework



```
namespace AzFramework
{
    template<typename Value>
    class Sample
    {
    public:
        virtual ~Sample() = default;
        using TimeType = unsigned int;
 
        Sample()
            : m_targetValue()
            , m_targetTimestamp(0)
            , m_previousValue()
            , m_previousTimestamp(0)
        {
        }
 
        void SetNewTarget(Value newValue, TimeType timestamp)     // <---- Network stack provides you these values every time it gets them.
        {
            m_targetValue = newValue;
            m_targetTimestamp = timestamp;
        }
 
        virtual Value GetInterpolatedValue(TimeType time) = 0;    // <---- Provide your own interpolation logic here.
 
        Value GetTargetValue() const
        {
            return m_targetValue;
        }
 
        TimeType GetTargetTimestamp() const
        {
            return m_targetTimestamp;
        }
 
    protected:
        void SetPreviousValue(Value previousValue, TimeType previousTimestamp)
        {
            m_previousValue = previousValue;
            m_previousTimestamp = previousTimestamp;
        }
 
        Value m_targetValue;
        TimeType m_targetTimestamp;
 
        Value m_previousValue;
        TimeType m_previousTimestamp;
    };
}
```

Doing no interpolation whatsoever is the simplest case, and that code already comes written. You'll find it in the same file: `dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`.

```
template<typename T>
class UninterpolatedSample;
 
template<>
class UninterpolatedSample<AZ::Vector3> final
    : public Sample<AZ::Vector3>
{
public:
    AZ::Vector3 GetInterpolatedValue(TimeType /*time*/) override final
    {
        return GetTargetValue();
    }
};
```

The code below is a linear interpolation implementation that ships with Lumberyard (`dev\Code\Framework\AzFramework\AzFramework\Math\InterpolationSample.h`).


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](editor-interpolation-reflection.md).
