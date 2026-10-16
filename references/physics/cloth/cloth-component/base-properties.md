# Cloth component: Cloth component, Base properties, Motion constraints properties

<a id="source-cloth-component"></a> <a id="source-cloth-component-1"></a> <a id="source-base-properties"></a> <a id="source-motion-constraints-properties"></a>

This feature ships as a preview release and may still change.

The **Cloth** component reads the vertices of whatever mesh it points at as cloth particles, then drives them with physical properties, forces, and constraints so the result behaves like fabric. Attach it to any entity that already carries a **Mesh** or **Actor** component. A single entity can hold several cloth components at once.

The **NVIDIA Cloth gem** is what supplies the **Cloth** component.

To learn how to work with the **Cloth** component, refer to Simulate cloth with NVIDIA Cloth.

**Contents**
+ Base properties
+ Motion constraints properties
+ Backstop properties
+ Damping properties
+ Inertia properties
+ Wind properties
+ Collision properties
+ Self Collision properties
+ Fabric stiffness properties
+ Fabric compression properties
+ Fabric stretch properties
+ Tether constraints properties
+ Quality properties

### Base properties

**Simulate in editor**
Turn on to run the cloth simulation directly inside the editor.

**Mesh node**
Picks which mesh node gets simulated as cloth. Only meshes that carry **Cloth** modifiers assigned through **FBX Settings** show up in this list.

**Mass**
A scale multiplier laid over the mass of every cloth particle. Setting this property to **0.0** freezes all the cloth particles in place.

**Custom Gravity**
Turn on to ignore the global gravity setting and dial in a gravity value just for this cloth.

**Gravity**
Defines the gravity acting on this cloth. Its default of **-9.81** along the **Z** axis matches standard gravity.
The **Custom Gravity** property is what unlocks the **Gravity** property.

**Gravity Scale**
A scale multiplier laid over the gravity acting on cloth particles.

**Stiffness frequency**
A stiffness exponent that tunes how stiff the overall cloth simulation feels. The engine applies this exponent per second to the following properties:
+ **Damping**
+ **Damping - Linear drag**
+ **Damping - Angular drag**
+ **Wind - Air drag coefficient**
+ **Wind - Air lift coefficient**
+ **Self collision - Stiffness**
+ **Fabric stiffness**
+ **Fabric compression**
+ **Fabric stretch**
+ **Tether - Stretch**

### Motion constraints properties

**Max distance**
The farthest a cloth particle is allowed to travel, measured in meters.

**Scale**
A scale value applied across all motion constraints.
**0.0**: the constraints do nothing.
**1.0**: the constraints take full effect.

**Bias**
A bias in meters folded into every motion constraint. Anything from **-Infinity** to **Infinity** is valid.

**Stiffness**
How stiff the motion constraints behave.
**0.0**: no stiffness reaches the constraints.
**1.0**: full stiffness reaches the constraints.
