# Implementing Node Behavior: Querying Inbound Data, Sending Outbound Data, Serializing "Hidden" Node Properties

<a id="source-querying-inbound-data"></a> <a id="source-sending-outbound-data"></a> <a id="source-serializing-hidden-node-properties"></a>

The **Delay** node example carries the inbound data slots **Time**, **Loop**, and **Hold**.

Illustration: Delay node inbound data slots ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)).

A node can read any Script Canvas property tagged with `ScriptCanvas_Property::Input` to carry out whatever processing it needs. You reach those properties through the helpers the code generator produces — `CountdownProperty::Get{PropertyName}(this);`. The source below lives at `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`.

```
m_countdownSeconds = CountdownProperty::GetTime(this);
m_looping = CountdownProperty::GetLoop(this);
m_holdTime = CountdownProperty::GetHold(this);
```

In many cases these properties can simply stay on the stack — there's no requirement to copy them into member variables. The **Delay** node, though, does cache the values in member variables.

### Sending Outbound Data

Plenty of nodes want to hand back a value or push data forward after computing something. In the **Delay** node, that role falls to the **Elapsed** slot, which outputs the elapsed time.

Illustration: Delay node Elapsed slot ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)).

To emit the elapsed time, the node fetches the **Elapsed** slot's ID and then pushes a data value into it (`dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`).

```
const SlotId elapsedSlot = CountdownProperty::GetElapsedSlotId(this); 
Datum o(Data::Type::Number(), Datum::eOriginality::Copy);
o.Set(m_elapsedTime);
if (auto* slot = GetSlot(elapsedSlot))
{
    PushOutput(o, *slot);
}
```

### Serializing "Hidden" Node Properties

There are situations where you want a node to serialize a property yet keep it off the node as a slot. That's exactly what the `Property` and `EditProperty` tags are for.

Apply the `Property` tag to serialize a property without ever surfacing it in the node's property grid. Since it isn't surfaced, users can't configure it.

The `EditProperty` tag serializes the property and also gives it an `EditContext`, which makes the property user-configurable from the node's property grid.


Prerequisites: [owning command, object or section context](adding-slots.md).
