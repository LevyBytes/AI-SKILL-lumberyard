# Lighting Arc: EBus Request Bus Interface, Enable, Disable

<a id="source-ebus-request-bus-interface"></a> <a id="source-enable"></a> <a id="source-disable"></a>

To talk to the other components in your game, call the request functions below over the EBus interface. This EBus lets you address an entity that carries an attached **Lightning Arc** component. It is reachable both at game run time and during editing, from C++, Lua, and the **Script Canvas** editor.

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Contents**
+ [Enable](ebus-request-bus-interface.md)
+ [Disable](ebus-request-bus-interface.md)
+ [Toggle](toggle.md)
+ [IsEnabled](toggle.md)
+ [SetTargets](toggle.md)
+ [GetTargets](toggle.md)
+ [SetDelay](toggle.md)
+ [GetDelay](toggle.md)
+ [SetDelayVariation](set-delay-variation.md)
+ [GetDelayVariation](set-delay-variation.md)
+ [SetStrikeTimeMin](set-delay-variation.md)
+ [GetStrikeTimeMin](set-delay-variation.md)
+ [SetStrikeTimeMax](set-delay-variation.md)
+ [GetStrikeTimeMax](set-delay-variation.md)
+ [SetStrikeFadeOut](set-strike-fade-out.md)
+ [GetStrikeFadeOut](set-strike-fade-out.md)
+ [SetStrikeSegmentCount](set-strike-fade-out.md)
+ [GetStrikeSegmentCount](set-strike-fade-out.md)
+ [SetStrikePointCount](set-strike-fade-out.md)
+ [GetStrikePointCount](get-strike-point-count.md)
+ [SetLightningDeviation](get-strike-point-count.md)
+ [GetLightningDeviation](get-strike-point-count.md)
+ [SetLightningFuzziness](get-strike-point-count.md)
+ [GetLightningFuzziness](get-strike-point-count.md)
+ [SetLightningVelocity](get-strike-point-count.md)
+ [GetLightningVelocity](get-lightning-velocity.md)
+ [SetBranchProbability](get-lightning-velocity.md)
+ [GetBranchProbablity](get-lightning-velocity.md)
+ [SetBranchMaxLevel](get-lightning-velocity.md)
+ [GetBranchMaxLevel](get-lightning-velocity.md)
+ [SetMaxStrikeCount](set-max-strike-count.md)
+ [GetMaxStrikeCount](set-max-strike-count.md)
+ [SetBeamSize](set-max-strike-count.md)
+ [GetBeamSize](set-max-strike-count.md)
+ [SetBeamTexTiling](set-max-strike-count.md)
+ [GetBeamTexTiling](set-max-strike-count.md)
+ [SetBeamTexShift](set-beam-tex-shift.md)
+ [GetBeamTexShift](set-beam-tex-shift.md)
+ [SetBeamTexFrames](set-beam-tex-shift.md)
+ [GetBeamTexFrames](set-beam-tex-shift.md)
+ [SetBeamTexFPS](set-beam-tex-shift.md)
+ [GetBeamTexFPS](set-beam-tex-shift.md)
+ [Request Bus Example Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning-arc.md#lightning-arc-ebus-example-script)

### Enable

Lets the component start emitting lightning arcs.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Disable

Stops lightning arc emission.

**Parameters**
None

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning Lighting Arc context](lightning-arc-component-properties.md).
