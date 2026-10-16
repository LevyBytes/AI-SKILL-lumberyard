# Camera Rig

<a id="source-camera-rig"></a> <a id="source-camera-rig-1"></a> <a id="source-camera-rig-component-properties"></a> <a id="source-target-acquirers"></a> <a id="source-acquire-by-tag"></a> <a id="source-acquire-by-entity-id"></a> <a id="source-look-at-behaviors"></a> <a id="source-offsetposition"></a> <a id="source-rotate-camera-target"></a>

The **Camera Rig** component lets you add and strip behaviors that drive your camera entity. Before you can use the camera component, your project needs the [Camera Framework Gem](../camera-framework-gem.md).

### Camera Rig Component Properties

The **Camera Rig** component has the following properties:

[ **Target acquirers**](component-properties.md)
A set of behaviors describing how a camera picks a target. The rig works through each acquirer in listed order until one lands a target.

[ **Look-at behaviors**](component-properties.md)
A set of behaviors that adjust the look-at target transform. The rig runs them in order to arrive at a final target transform.

[ **Transform behaviors**](slide-along-axis-based-on-angle.md)
A set of behaviors that adjust the camera transform off the look-at target transform. The rig runs them in order before it sets the camera component's transform.

### Target Acquirers

**Target Acquirers** spot valid targets and grab their transforms for the rest of the rig behaviors to use.

### Acquire By Tag

**AcquireByTag** has the following properties:

**Target tag**
Locate a target by its tag. When several entities turn up, the first to answer wins.

**Use Target Rotation**
When ticked, factors the target's rotation into how the camera behaves.

**Use Target Position**
When ticked, factors the target's position into how the camera behaves.

### Acquire By Entity Id

**AcquireByEntityId** has the following properties:

**Entity Target**
Pick a specific entity to serve as the camera target

**Use Target Rotation**
When ticked, factors the target's rotation into how the camera behaves.

**Use Target Position**
When ticked, factors the target's position into how the camera behaves.

### Look-at Behaviors

**Look-at Behaviors** alter the target transform so as to shape camera behavior.

### OffsetPosition

Reach for **OffsetPosition** when you want to shift the target transform's position. A position often comes off the base of a model. Say, though, that you'd rather fix it 1.8 meters up from that base; this property gives you that positional offset.

**Look-at Behaviors** has the following properties:

**Positional Offset**
Vector displacement of the target transform's position.

**Offset Is Relative**
When ticked, uses local coordinates. When unticked, uses world-basis vectors for the offset.

### Rotate Camera Target

Reach for **Rotate Camera Target** to turn the target independently of its source target. A common use is letting a character glance upward and downward while the body stays unpitched.

**Rotate Camera Target** has the following properties:

**Axis of Rotation**
The target cardinal axis the camera rotates around. Pick the **X**, **Y**, or **Z** axis.

**Event Name**
Name of the event supplying the rotation values.

**Invert Axis**
When ticked, flips the axis of rotation.

**Rotation Speed Scale**
Multiplier applied to incoming input values to scale how fast the rotation goes.
