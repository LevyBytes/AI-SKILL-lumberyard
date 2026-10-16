# Script Canvas Tags for AZ Code Generator: Generating the Node Topology

<a id="source-generating-the-node-topology"></a>

With the node declared, your next job is to lay out the node's topology. A range of tags can go into that topology, as the table below lists.

****

| **Tag** | **Description** |
| --- | --- |
| ScriptCanvas_In | Gives the node a named Input execution slot. |
| ScriptCanvas_Out | Gives the node a named Output execution slot. |
| ScriptCanvas_Property | Place this ahead of a class member variable you'd like Script Canvas to edit and script against. Out of the box it surfaces with both an Input and an Output slot, though the Input or Output attributes let you expose just one side. |
| ScriptCanvas_PropertyWithDefaults | Behaves like ScriptCanvas_Property, except it also supplies default values. |
| Property | Serializes a property to the serialization context when that property needn't be editable or serve as input. See [Serializing "Hidden" Node Properties](../implementing-node-behavior/querying-inbound-data.md) for more. |
| EditProperty | Serializes a property and, on top of that, gives it an EditContext where EditContext attributes apply. See [Serializing "Hidden" Node Properties](../implementing-node-behavior/querying-inbound-data.md) for more. |

Every one of these tags exposes attributes you can configure. The `Countdown.h` (**Delay**) node, for example, defines this topology:

```
// Inputs
ScriptCanvas_In(ScriptCanvas_In::Name("In", "When signalled, execution is delayed at this node according to the specified properties.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract })); 
ScriptCanvas_In(ScriptCanvas_In::Name("Reset", "Resets the delay.")
                ScriptCanvas_In::Contracts({ DisallowReentrantExecutionContract })); 
// Outputs
ScriptCanvas_Out(ScriptCanvas_Out::Name("Out", "Signalled when the delay reaches zero.")); 
// Data
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Time", "Amount of time to delay, in seconds")
    ScriptCanvas_Property::Input); 
ScriptCanvas_Property(bool,
    ScriptCanvas_Property::Name("Loop", "If true, the delay will restart after triggering the Out slot") ScriptCanvas_Property::ChangeNotify(AZ::Edit::PropertyRefreshLevels::EntireTree)
    ScriptCanvas_Property::Input); 
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Hold", "Amount of time to wait before restarting, in seconds") ScriptCanvas_Property::Visibility(&Countdown::ShowHoldTime)
    ScriptCanvas_Property::Input); 
ScriptCanvas_Property(float,
    ScriptCanvas_Property::Name("Elapsed", "The amount of time that has elapsed since the delay began.") ScriptCanvas_Property::Visibility(false)
    ScriptCanvas_Property::Output
    ScriptCanvas_Property::OutputStorageSpec
);
```

Over in the **Script Canvas** editor, the node surfaces the **Time**, **Loop**, **Hold**, and **Elapsed** properties just defined:

Illustration: Properties on the Delay node ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes-az-code-generator-tags.md)).


Prerequisites: [owning command, object or section context](overview.md).
