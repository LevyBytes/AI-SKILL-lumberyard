# Script Canvas and the Behavior Context: Displaying EBus Event Parameter Names in Script Canvas Nodes

<a id="source-displaying-ebus-event-parameter-names-in-script-canvas-nodes"></a>

So that parameter names show up correctly for your EBus events, be sure to give custom names when you reflect those events to the behavior context.

Skip naming the parameters and they fall back to default display names such as "1", "2", or "3", as in the image below:

Illustration: Default parameter names displayed ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

The event node in that image came out of the following code:

```
if (auto behaviorContext =
    azrtti_cast < AZ::BehaviorContext * >(reflectContext))
{
    behaviorContext->EBus < MyBus > ("MyBus")
      // This is the category that appears in the Node Palette window
      ->Attribute (AZ::Script::Attributes::Category,
		   "Rendering")->Event ("SomeEvent",
					&MyBus::Events::SomeEvent);
}
```

This next version of the same code attaches the parameter names `FirstParam` and `SecondParam`, plus matching tooltip text, to the `Event` function:

```
if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflectContext))
{
    behaviorContext->EBus<MyBus>("MyBus")
        // This is the category that appears in the Node Palette window
        ->Attribute(AZ::Script::Attributes::Category, "Rendering") 
        ->Event("SomeEvent", &MyBus::Events::SomeEvent, { { { "FirstParam" , "First Param Tooltip" }, { "SecondParam", "Second Param Tooltip" } } });
}
```

Over in the node palette window, the parameter names now read exactly as specified:

Illustration: Specified parameter names displayed ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-behavior-context.md)).

**Alternate Syntax**
There's also this alternate syntax, which builds the parameter override instances first and then hands them to the `Event` function:

```
if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflectContext))
{
    AZ::BehaviorParameterOverrides someEventParam1 = { "FirstParam", "First Param Tooltip" };
    AZ::BehaviorParameterOverrides someEventParam2 = { "SecondParam", "Second Param Tooltip" };
    behaviorContext->EBus<MyBus>("MyBus")
        // This is the category that appears in the Node Palette window
        ->Attribute(AZ::Script::Attributes::Category, "Rendering") 
        ->Event("SomeEvent", &MyBus::Events::SomeEvent, { {someEventParam1, someEventParam2} });
}
```


Prerequisites: [owning Script Canvas and the Behavior Context context](overview.md).
