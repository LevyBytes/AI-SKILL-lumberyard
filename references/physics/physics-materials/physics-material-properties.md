# Physics materials

<a id="source-physics-materials-physx-scene-queries-render-asynchronous-shadow-proxies-"></a> <a id="source-overview"></a> <a id="source-physics-materials"></a> <a id="source-physics-materials-1"></a> <a id="source-physics-material-properties"></a>

Through properties such as friction and restitution (bounce), physics materials govern a PhysX collider's reaction to collisions. Within Lumberyard you assign a physics material to each PhysX collider and keep those materials in a physics material library that you build using the **Asset Editor**. A single library can hold every physics material for a project, or you can split them into separate libraries by material type.

**Tip**
Keeping everything in one library makes it simpler to view all of a project's physics materials and their properties at once.

**Topics**
+ [Physics material properties](physics-material-properties.md)
+ [Create a physics material](create-a-physics-material.md)
+ [Assign a physics material library](create-a-physics-material.md)
+ [Assign a physics material](create-a-physics-material.md)
+ [Assign physics materials per face](create-a-physics-material.md)
+ [**Terrain physics materials**](create-a-physics-material.md)

### Physics material properties

Illustration: Physics material interface. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)).

****Surface Type****
The physics material's name.

****Dynamic Friction****
The friction coefficient applied while the PhysX collider is in motion.
**0.0**: No friction.

****Static Friction****
The friction coefficient applied while the PhysX collider is at rest.
**0.0**: No friction.

****Restitution****
How much energy the PhysX collider keeps after a collision (bounce).
**0.0**: No bounce.
**1.0**: Maximum bounce.

****Friction combine****
Sets the rule for combining two colliding PhysX colliders' physics-material frictions.
**Average**: Averages the two contacting materials' values. This is the default value.
**Minimum**: Takes whichever contacting material has the lower value.
**Maximum**: Takes whichever contacting material has the higher value.
**Multiply**: Multiplies the two contacting materials' values together.

****Restitution combine****
Sets the rule for combining two colliding PhysX colliders' physics-material restitutions.
**Average**: Averages the two contacting materials' values. This is the default value.
**Minimum**: Takes whichever contacting material has the lower value.
**Maximum**: Takes whichever contacting material has the higher value.
**Multiply**: Multiplies the two contacting materials' values together.

****Debug Color****
What color the physics material shows as in debug view.

**Note**
On a collision, **Friction combine** and **Restitution combine** decide the applied friction and restitution by following this precedence.
**Average**
**Minimum**
**Multiply**
**Maximum**
