# Implementing Node Behavior: Implementing Node Behavior, Adding Slots, Receiving Input Signals, Sending Output Signals

<a id="source-implementing-node-behavior"></a> <a id="source-implementing-node-behavior-1"></a> <a id="source-adding-slots"></a> <a id="source-receiving-input-signals"></a> <a id="source-sending-output-signals"></a>

Once the node's topology is in place, you can turn your attention to coding what the node actually does.

### Adding Slots

Beyond setting up topology with AZ Code Generator, you may also add execution and/or data slots by hand if that suits you better. The example below, drawn from the **IsNull** logic node, attaches a **Reference** input slot for the data reference plus an **Is Null** output slot. That output slot hands back a Boolean based on how the input data evaluates. The source sits at `\dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Logic\IsNull.cpp`.

```
void IsNull::OnInit()
{
    AZStd::vector<ContractDescriptor> contracts;
    auto func = []() { return aznew IsReferenceTypeContract(); };
    ContractDescriptor descriptor{ AZStd::move(func) };
    contracts.emplace_back(descriptor); 
    AddInputDatumUntypedSlot("Reference", &contracts);
    AddOutputTypeSlot("Is Null", "", AZStd::move(Data::Type::Boolean()), OutputStorage::Optional);
}
```

Once the node initializes, those added slots turn up in the Script Canvas editor.

Illustration: Slots added to the Is Null node ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)).

### Receiving Input Signals

A node receives an input signal whenever one of its execution slots fires. Work out which signal fired by implementing `OnInputSignal`, as below.

```
void OnInputSignal(const SlotId&) override; 
```

For the input signal's ID, AZ Code Generator supplies handy helper functions inside a namespace tied to the generated node. Those helpers make reaching a node's properties and slot IDs straightforward.

Take the **Delay** node: it has two input slots that can fire — **In** and **Reset**.

Illustration: Delay node In and Reset input slots ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)).

In the code that follows, the **Delay** node's **In** and **Reset** slots call the generated helpers `CountdownProperty::GetInSlotId(this)`; and `CountdownProperty::GetResetSlotId(this)`; to obtain their IDs. The source comes from `dev\Gems\ScriptCanvas\Code\Include\ScriptCanvas\Libraries\Time\Countdown.cpp`.

```
void Countdown::OnInputSignal(const SlotId& slot)
{
    const SlotId& inSlotId = CountdownProperty::GetInSlotId(this);
    const SlotId& resetSlotId = CountdownProperty::GetResetSlotId(this); 
    if (slot == resetSlotId || (slot == inSlotId && !AZ::TickBus::Handler::BusIsConnected()))
    {
        // Disconnect required when resetting
        AZ::TickBus::Handler::BusDisconnect(); 
        m_countdownSeconds = CountdownProperty::GetTime(this);
        m_looping = CountdownProperty::GetLoop(this);
        m_holdTime = CountdownProperty::GetHold(this); 
        m_currentTime = m_countdownSeconds; 
        AZ::TickBus::Handler::BusConnect();
    }
}
```

With those IDs in hand, you can decide what the node ought to do next.

### Sending Output Signals

When the **Delay** node wraps up, it calls `SignalOutput(outSlot)` to let the output slot know execution can move on.

Illustration: The Delay node Out slot ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-implementing-behavior.md)).

Calling that function means you need the output slot ID to pass in. The sample below is from `Duration.cpp`.

```
const SlotId doneSlot = DurationProperty::GetDoneSlotId(this);
[...]
SignalOutput(doneSlot);
```

**Note**
Should your node connect to one or more buses over its lifetime, make sure it disconnects from them before exiting. Otherwise it could keep handling events it no longer ought to.
