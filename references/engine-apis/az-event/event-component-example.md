# AZ::Event: AZ::Event, AZ::Event<...> - class ExampleEventComponent



```
class ExampleEventComponent
   : public AZ::Component
{
public:
    using Event1Type = AZ::Event<const AZ::Vector3&>;
    using Event2Type = AZ::Event<float, float>;
 
    void Tick(bool value1Changed, const AZ::Vector3& value1,
        bool value2Changed, const AZ::Vector2& value2)
    {
        // Update component state
        if (value1Changed)
        {
            m_event1.Signal(value1);
        }
 
        if (value2Changed)
        {
            m_event2.Signal(value2.x, value2.y);
        }
    }
 
    void ConnectEvent1Handler(Event1Type::Handler& handler) { handler.Connect(m_event1); }
    void ConnectEvent2Handler(Event2Type::Handler& handler) { handler.Connect(m_event2); }
private:
    Event1Type m_event1;
    Event2Type m_event2;
};
 
class ExampleHandlerComponent
   : public AZ::Component
{
public:
    ExampleHandlerComponent()
       : m_handler1([this](const AZ::Vector3& value) { this->OnEvent1Invoked(value); })
       , m_handler2([this](float value2x, float value2y) { this->m_value2x = value2x; this->m_value2y = value2y;})
    {
    }
 
    void Activate()
    {
        ExampleEventComponent* eventComponent = GetEntity()->FindComponent<ExampleEventComponent>();
        if (eventComponent)
        {
            eventComponent->ConnectEvent1Handler(m_handler1);
            eventComponent->ConnectEvent2Handler(m_handler2);
        }
    }
 
    void OnEvent1Invoked(const AZ::Vector3& value)
    {
        // Consume the vector value here.
    }
private:
    float m_value2x = 0.0f;
    float m_value2y = 0.0f;
    ExampleEventComponent::Event1Type::Handler m_handler1;
    ExampleEventComponent::Event2Type::Handler m_handler2;
};
```

**Performance**
`AZ::Event` comes in roughly 20% faster than even EBus's lambda syntax, and more than 40% faster than EBus's member-function-pointer model. Those deltas scale linearly with handler count, so `AZ::Event` stays 40% ahead of standard EBus member function pointers whether you've got 1,000 handlers attached or 1,000,000.

For a side-by-side of the EBus handler implementation against `AZ::Event`, the EBus version of signaling one value's change reads as follows.


Prerequisites: [owning section or bus context](overview.md), [complete section setup and conditions](overview.md).
