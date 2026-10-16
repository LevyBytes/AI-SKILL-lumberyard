# Behavior Context: Enums, EBus

<a id="source-enums"></a> <a id="source-ebus"></a>

Enums land in the behavior context globally. That is why handing them unique names matters.

The example below reflects the enum `GE_VALUE1` along with two of its possible values globally into the behavior context.

```
behaviorContext->Enum<(int)GE_VALUE1>("GE_VALUE1"); 
behaviorContext->Enum<(int)GlobalClassEnum::Value1>("Value1");
behaviorContext->Enum<(int)GlobalClassEnum::Value2>("Value2");
```

### EBus

Binding an EBus to the behavior context is what makes scripting modular and event-driven. The two principal reasons to reflect EBuses into the behavior context are event handlers and events.

Since EBuses are so configurable, which features open up hinges on how a given EBus was set up. For more information, see the [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).


Prerequisites: [owning section or bus context](classes.md).
