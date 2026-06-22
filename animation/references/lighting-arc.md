# Lighting Arc

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Lighting Arc

****

| --- |
| This feature is in [preview] release and is subject to change. |

Short arcs (sometimes called sparks) can be drawn between an emitter and a list of target entities using the **Lightning Arc** component. As each arc fires, it leaps from the center of the entity that carries the **Lightning Arc** component to the center of a target entity.

Before the **Lightning Arc** component will work, the Lightning Arc gem has to be enabled. See [Lightning Arc Gem](gems-system-gem-lightning-arc.md) for details.

**Example**
Here, the **Lightning Arc** component sits on the entity in the middle, and the arc leaps at random among three targets. The example relies on the Lightning Arc gem's default lightning material together with the `Tesla_core` arc preset. See [Customizing a Lightning Arc Preset](gems-system-gem-lightning-arc-presets.md) for details.

![[Add the Lightning Arc component to your entity to create lightning arcs that jump between entities.]]

**Topics**
+ [Lightning Arc Component Properties](#component-lightning-arc-properties)
+ [EBus Request Bus Interface](#component-lightning-arc-ebus-request)
+ [EBus Notification Bus Interface](#lightning-arc-component-notification-bus-interface)

### Lightning Arc Component Properties

These are the properties exposed by the **Lightning Arc** component:

**Enabled**
Controls whether the **Lightning Arc** component fires arcs.

**Targets**
The set of targets that the **Lightning Arc** component fires arcs toward.

**Material**
The material used for the lightning arc. No particular material type is required here, though pairing the [Illum shader](shader-ref-illum.md) with a texture that has opacity is the recommended approach.
The default files live in this directory: `Gems\LightningArc\Assets\materials\effects`
Default value: None

**Arc Preset Name**
The name of the active arc preset; the preset is defined within the `lightningarceffects.xml` file. Editing any arc parameter in that file switches this field to `<Custom>`.
You can locate the available arc preset names in this directory: `Gems\LightningArc\Assets\libs\lightningarc\lightningarceffects.xml `

**Refresh Presets**
After editing the `lightningarceffects.xml` file, click **Refresh Presets** to pull in the latest arc preset names.

### Arc Parameters

These are the lightning options on the **Lightning Arc** component:

**Contents**
+ [Lightning](#component-lightning-arc-parameters-lightning)
+ [Branch](#component-lightning-arc-branch-)
+ [Strike](#component-lightning-arc-strike-)
+ [Beam](#component-lightning-arc-beam-)

#### Lightning

**Deviation**
How much deviation the arcs receive. Lower the value to give the arc a smoother look.

**Fuzziness**
How much noise the arcs receive.

**Velocity**
How quickly an arc rises after being fired.

#### Branch

These are the branch options on the **Lightning Arc** component:

**Max Level**
The most branches an arc can produce. See [SetBranchMaxLevel](#lightning-arc-ebus-set-branch-max-level) for details.

**Probability**
How probable it is that a child branch grows out of an arc. See [SetBranchProbability](#lightning-arc-ebus-set-branch-probability) for details.

#### Strike

These are the strike options on the **Lightning Arc** component:

**Time Min**
The shortest time an arc stays alive.

**Time Max**
The longest time an arc stays alive.

**Fade Out**
How long an arc takes to fade away.

**Segment Count**
How many segments make up an arc. Add more segments to give the arcs a more winding look.

**Point Count**
How many points each segment has. Add more points to amplify the noise effect set by the **Fuzziness** parameter.

**Max Strike Count**
How many arcs this **Lightning Arc** component can keep alive simultaneously.

#### Beam

These are the beam options on the **Lightning Arc** component:

**Size**
How wide the arcs from the **Lightning Arc** component are. Branches that split off the beam come out at half this width.

**Tex Tiling**
Texture tiling derived from the arc beam's world size. See [SetBeamTexTiling](#lightning-arc-ebus-set-beam-tex-tiling) for details.

**Tex Shift**
How quickly the arc's animation cycles through textures. See [SetBeamTexShift](#lightning-arc-ebus-set-beam-tex-shift) for details.

**Tex Frames**
How many frames make up the arc's animation.

**Tex FPS**
How many frames per second the arc's animation runs at.

### Timing

These are the timing options on the **Lightning Arc** component:

**Delay**
The time, in seconds, between fired arcs.

**Delay Variation**
How much the time between fired arcs varies. See [SetDelayVariation](#lightning-arc-ebus-set-delay-variation) for details.

### EBus Request Bus Interface

To talk to the other components in your game, call the request functions below over the EBus interface. This EBus lets you address an entity that carries an attached **Lightning Arc** component. It is reachable both at game run time and during editing, from C++, Lua, and the **Script Canvas** editor.

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).

**Contents**
+ [Enable](#lightning-arc-ebus-enable)
+ [Disable](#lightning-arc-ebus-disable)
+ [Toggle](#lightning-arc-ebus-toggle)
+ [IsEnabled](#lightning-arc-ebus-is-enabled)
+ [SetTargets](#lightning-arc-ebus-set-targets)
+ [GetTargets](#lightning-arc-ebus-get-targets)
+ [SetDelay](#lightning-arc-ebus-set-delay)
+ [GetDelay](#lightning-arc-ebus-get-delay)
+ [SetDelayVariation](#lightning-arc-ebus-set-delay-variation)
+ [GetDelayVariation](#lightning-arc-ebus-get-delay-variation)
+ [SetStrikeTimeMin](#lightning-arc-ebus-set-strike-time-min)
+ [GetStrikeTimeMin](#lightning-arc-ebus-get-strike-time-min)
+ [SetStrikeTimeMax](#lightning-arc-ebus-set-strike-time-max)
+ [GetStrikeTimeMax](#lightning-arc-ebus-get-strike-time-max)
+ [SetStrikeFadeOut](#lightning-arc-ebus-set-strike-fade-out)
+ [GetStrikeFadeOut](#lightning-arc-ebus-get-strike-fade-out)
+ [SetStrikeSegmentCount](#lightning-arc-ebus-set-segment-count)
+ [GetStrikeSegmentCount](#lightning-arc-ebus-get-segment-count)
+ [SetStrikePointCount](#lightning-arc-ebus-set-strike-point-count)
+ [GetStrikePointCount](#lightning-arc-ebus-get-strike-point-count)
+ [SetLightningDeviation](#lightning-arc-ebus-set-lightning-deviation)
+ [GetLightningDeviation](#lightning-arc-ebus-get-lightning-deviation)
+ [SetLightningFuzziness](#lightning-arc-ebus-set-lightning-fuzziness)
+ [GetLightningFuzziness](#lightning-arc-ebus-get-lightning-fuzziness)
+ [SetLightningVelocity](#lightning-arc-ebus-set-lightning-velocity)
+ [GetLightningVelocity](#lightning-arc-ebus-get-lightning-velocity)
+ [SetBranchProbability](#lightning-arc-ebus-set-branch-probability)
+ [GetBranchProbablity](#lightning-arc-ebus-get-branch-probability)
+ [SetBranchMaxLevel](#lightning-arc-ebus-set-branch-max-level)
+ [GetBranchMaxLevel](#lightning-arc-ebus-get-branch-max-level)
+ [SetMaxStrikeCount](#lightning-arc-ebus-set-max-strike-count)
+ [GetMaxStrikeCount](#lightning-arc-ebus-get-max-strike-count)
+ [SetBeamSize](#lightning-arc-ebus-set-beam-size)
+ [GetBeamSize](#lightning-arc-ebus-get-beam-size)
+ [SetBeamTexTiling](#lightning-arc-ebus-set-beam-tex-tiling)
+ [GetBeamTexTiling](#lightning-arc-ebus-get-beam-tex-tiling)
+ [SetBeamTexShift](#lightning-arc-ebus-set-beam-tex-shift)
+ [GetBeamTexShift](#lightning-arc-ebus-get-beam-tex-shift)
+ [SetBeamTexFrames](#lightning-arc-ebus-set-beam-tex-frames)
+ [GetBeamTexFrames](#lightning-arc-ebus-get-beam-tex-frames)
+ [SetBeamTexFPS](#lightning-arc-ebus-set-beam-tex-fps)
+ [GetBeamTexFPS](#lightning-arc-ebus-get-beam-tex-fps)
+ [Request Bus Example Script](#lightning-arc-ebus-example-script)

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

### Toggle

Flips lightning arc emission on or off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### IsEnabled

Reports whether the **Lightning Arc** component is emitting lightning arcs.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetTargets

Assigns the target entities that the **Lightning Arc** component fires arcs toward.

**Parameters**
`AZStd::vector<AZ::EntityId>`
Type: Vector of entity IDs.

**Return**
None

**Scriptable**
Yes

### GetTargets

Yields the target entities that the **Lightning Arc** component fires arcs toward.

**Parameters**
None

**Return**
`AZStd::vector<AZ::EntityId>`
Type: Vector of entity IDs.

**Scriptable**
Yes

### SetDelay

Assigns the time, in seconds, between fired arcs.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetDelay

Yields the time, in seconds, between fired arcs.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### SetDelayVariation

Assigns the variation in time between fired arcs.

A random range is layered onto the **Delay** parameter to work out when the next arc fires.

The random variation falls within this range: [delay variation * `0.5`, delay variation].

So if the delay is `2.0` and the delay variation is `1.0`, the gap between arc emissions ranges over [`2.5` and `3.0`].

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetDelayVariation

Yields the variation in time between fired arcs.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### SetStrikeTimeMin

Assigns the shortest time that an arc stays alive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeTimeMin

Yields the shortest time that an arc stays alive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetStrikeTimeMax

Assigns the longest time that an arc stays alive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeTimeMax

Yields the longest time that an arc stays alive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetStrikeFadeOut

Assigns how long an arc takes to fade away.

**Note**
Lumberyard handles this fade internally by shrinking the size toward `0` rather than altering transparency.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetStrikeFadeOut

Yields how long an arc takes to fade away.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetStrikeSegmentCount

Assigns how many segments make up an arc.

Add more segments to give the arcs a more winding look. A **Lightning arc** component needs at least `1` segment. Supplying `0` triggers a warning and `1` is substituted.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetStrikeSegmentCount

Yields how many segments make up an arc.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetStrikePointCount

Assigns how many points each segment has.

**Note**
Add more points to amplify the noise effect set by the **Fuzziness** parameter. A **Lightning arc** component needs at least `1` point. Supplying `0` triggers a warning and `1` is substituted.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetStrikePointCount

Yields how many points each segment of an arc has.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetLightningDeviation

Assigns how much deviation the arcs receive.

**Note**
Lower the value to give the arc a smoother look.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightningDeviation

Yields how much deviation the arcs receive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningFuzziness

Assigns how much noise the arcs receive.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightningFuzziness

Yields how much noise the arcs receive.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningVelocity

Assigns how quickly an arc rises after it fires.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightningVelocity

Yields how quickly an arc rises after it fires.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBranchProbability

Assigns how probable it is that a branch grows off an arc.

A branch (or child arc) is an arc carrying half the size and intensity of its parent. It shares its parent's emission point and target.
+ A value of `0` keeps branches from forming.
+  A value of `0.5` gives a 50% chance of producing a branch.
+  A value of `2.0` gives a 100% chance of producing two branches.

For how to cap the number of branches, see [SetBranchMaxLevel](#lightning-arc-ebus-set-branch-max-level).

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBranchProbablity

Yields how probable it is that a branch grows off the parent arc.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBranchMaxLevel

Assigns the most branches that can grow off the parent arc.
+ A value of `0` keeps branches from forming, no matter the branch probability.
+ A value of `3` allows between `0` and `3` branches to form, subject to the branch probability.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetBranchMaxLevel

Yields the most branches permitted to grow off the parent arc.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetMaxStrikeCount

Assigns how many arcs this **Lightning Arc** component can keep alive at once, counting both parent and branch arcs.

**Parameters**
Type: `AZ::u32`

**Return**
None

**Scriptable**
Yes

### GetMaxStrikeCount

Yields the largest number of arcs this **Lightning Arc** component can keep alive at once.

**Parameters**
None

**Return**
Type: `AZ::u32`

**Scriptable**
Yes

### SetBeamSize

Assigns the width of the generated arcs. Branch arcs come out at half this width.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamSize

Yields the width of the generated arcs.

**Parameters**
None

**Return**
Float

**Scriptable**
Yes

### SetBeamTexTiling

Assigns the texture tiling derived from the arc beam's world size.
+ A value of `2.0` wraps the texture around twice per meter.
+ A value of `0.25` wraps the texture around four times per meter.

**Note**
This parameter affects only the texture map's U coordinate.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexTiling

Yields the texture tiling parameter for the arc beam.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBeamTexShift

Assigns how quickly the arc's animation moves through textures.

**Note**
The texture coordinate's U value advances at the rate you set. The V value is computed automatically to pick the right frame.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexShift

Yields how quickly the arc's animation moves through textures.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBeamTexFrames

Assigns how many frames make up an arc's animation.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexFrames

Yields how many frames make up an arc's animation.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetBeamTexFPS

Assigns how many frames per second an arc's animation runs at.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetBeamTexFPS

Yields how many frames per second an arc's animation runs at.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### Request Bus Example Script

```
function example:OnActivate()
    -- Send some events to a LightningArcComponent attached to the same entity as this script
    LightningArcComponentRequestBus.Event.Toggle(self.entityId)
    LightningArcComponentRequestBus.Event.SetDelayVariation(self.entityId, 0.4)
end
```

### EBus Notification Bus Interface

To talk to the other components in your game, use the notification functions below over the **Lightning Arc** component's notification EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnSpark

Fires an event whenever the named component sparks.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Notification Bus Example Script

```
function example:OnActivate()
    -- Listen for lightning arc notifications on the same entity to which this script is attached
    self.lightningArcHandler = LightningArcComponentNotificationBus.Connect(self, self.entityId)
end

function example:OnSpark()
    Debug.Log("On Spark Triggered")
end

function example:OnDeactivate()
    self.lightningArcHandler:Disconnect()
end
```
