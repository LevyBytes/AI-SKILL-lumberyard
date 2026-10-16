# Behavior Context in Depth: Nested Classes, EBus

<a id="source-nested-classes"></a> <a id="source-ebus"></a>

Binding a nested class to the behavior context has to happen from inside a function on the nested class itself. C++'s rules about reaching nested class members from outside scopes make this necessary.

The counterexample below is a badly formed nested class. This code doesn't work.

```
//Bad nested class
class Outer
{
public:
    AZ_TYPE_INFO(Outer, "...");
    static void Reflect(AZ::ReflectContext* context);
    class Inner
    {
    public:
        AZ_TYPE_INFO(Inner, "...");
 
        int m_member = 0;
    }; 
};

void Outer::Reflect(AZ::ReflectContext* context)
{
    if (AZ::BehaviorContext* behavior = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behavior->Class<Inner>("OuterInner")
            ->Property("member", BehaviorValueProperty(&Inner::m_member))
            ;
    }
}
```

The code below shows a properly formed nested class.

```
//Good nested class 
class Outer
{
public:
    AZ_TYPE_INFO(Outer, "...");
    static void Reflect(AZ::ReflectContext* context);

    class Inner
    {
    public:
        AZ_TYPE_INFO(Inner, "...");
        static void Reflect(AZ::ReflectContext* context);

        int m_member = 0;
    };
};

void Outer::Reflect(AZ::ReflectContext* context)
{
    Inner::Reflect(context);
}

void Outer::Inner::Reflect(AZ::ReflectContext* context)
{
    if (AZ::BehaviorContext* behavior = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behavior->Class<Inner>("OuterInner")
            ->Property("member", BehaviorValueProperty(&Inner::m_member))
            ;
    }
}
```

### EBus

`EBus` reflects Lumberyard event bus messages. Which of `Broadcast`, `Event` (with ID), and `Queuing` get reflected depends on how your EBus is configured. Queuing is a generic function that runs once the bus messages are consumed.
+ **Event** - Reflects an EBus event. According to your EBus configuration, Lumberyard auto-reflects `Broadcast`, `Event`, `QueueBroadCast`, and `QueueEvent.`
+ **Handler** - Reflects a class you have to write so that messages flow from the EBus into behavior context methods. You build a class that watches the chosen EBus and relays its messages to the behavior context. This is required because the behavior context can't promise a handler exists for every message. If a message expects a result, hand it a default result for the case where the behavior context user doesn't handle it. Bear in mind the system spins up as many of these handlers as the behavior context calls for, and the handlers may run on different threads, so steer clear of static storage for values that change. The clearest way to grasp this is to study the example that follows.


Prerequisites: [owning Behavior Context in Depth context](reflection-api.md).
