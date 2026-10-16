# Cloth component: Backstop properties, Damping properties, Inertia properties, Wind properties

<a id="source-backstop-properties"></a> <a id="source-damping-properties"></a> <a id="source-inertia-properties"></a> <a id="source-wind-properties"></a>

**Note**
You only see Backstop properties when the **Cloth** modifier for the chosen **Mesh node** declares a **Backstop** vertex color stream in **FBX Settings**.

**Radius**
How large, in meters, the backstop sphere is.

**Back offset**
The meter offset for backstop spheres sitting behind the cloth.

**Front offset**
The meter offset for backstop spheres sitting in front of the cloth.

### Damping properties

**Damping**
Damping applied to cloth particle velocity.
**0.0**: leaves velocity untouched.
**1.0**: drops velocity to zero.

**Linear Drag**
The share of velocity passed on to cloth particles.
**0.0**: the particles feel nothing.
**1.0**: the global particle velocity is damped.

**Angular Drag**
The share of angular velocity passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: the global particle angular velocity is damped.

### Inertia properties

**Linear**
The share of linear acceleration passed on to cloth particles.
**0.0**: the particles feel nothing.
**1.0**: linear acceleration is physically accurate.

**Angular**
The share of angular acceleration passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: angular acceleration is physically accurate.

**Centrifugal**
The share of angular velocity passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: angular velocity is physically accurate.

### Wind properties

**Note**
Wind from these component properties touches only the cloth tied to this component. If you need wind that reaches multiple components spread across several entities, see Create global or localized wind forces with PhysX.

**Note**
When both the **Air drag** and **Air lift** coefficients below sit at **0.0**, wind is switched off entirely.

**Enable local wind velocity**
Turn on to give this cloth its own **Local velocity** for wind. Leave it off and the velocity coming from Physics::WindBus is used instead.

**Local velocity**
A wind vector (direction plus magnitude) expressed in world coordinates. The bigger the magnitude, the stronger the wind force.
The **Enable local wind velocity** property is what enables the wind **Local velocity** property.

**Air drag coefficient**
Sets how strongly air drag pulls on the cloth particles.

**Air lift coefficient**
Sets how strongly air lift acts on the cloth particles.

**Air density**
The air density that feeds the drag and lift math.


Prerequisites: [owning Cloth component context](base-properties.md).
