# Script Canvas and the Behavior Context: Common Programming Problems

<a id="source-common-programming-problems"></a>

Below are a few problems that crop up often when programming with Script Canvas and the behavior context.

**I reflected my class to the behavior context, but it doesn't appear in Script Canvas.**
Both the serialization context and the behavior context share the same `Reflect` function:

```
Reflect(AZ::ReflectContext*)
```

A frequent slip is letting the reflection scopes run together — for example, tucking the `BehaviorContext` reflection inside the `SerializeContext` scope. The code examples below contrast the problem with the fix.

**Problem**

```
void Example::Reflect(AZ::ReflectContext* context)
{
    if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
    {
        serializeContext->Class<Example>()
            ->Version(1)
            ;
 
        // Problem! BehaviorContext is inside the SerializeContext scope and will not get reflected.
        if (AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
        {
            behaviorContext->Class<Example>()
                ->Method("IsValid", &Example::IsValid)
                ;
        }
    }
}
```

**Solution**

```
void Example::Reflect(AZ::ReflectContext* context)
{
    if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
    {
        serializeContext->Class<Example>()
            ->Version(1)
            ;
    }
 
    // Correct! Each context requires its own scope as this function is called multiple times (once per context)
    if (AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behaviorContext->Class<Example>()
            ->Method("IsValid", &Example::IsValid)
            ;
     }
}
```

**I exposed a new EBus to the Behavior Context, but my handler is not getting called.**
Say you built an EBus handler and exposed it to script correctly, yet the event never fires when you try to receive it in Script Canvas.

The culprit is an easy thing to overlook: a freshly implemented EBus handler has to be connected before it can receive any events. The remedy is to make sure your component connects to the bus, as in this example:

```
MyBus::BusConnect()
```

Depending on which kind of bus it is, you may need to give an ID to connect to. For more, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).


Prerequisites: [owning Script Canvas and the Behavior Context context](overview.md).
