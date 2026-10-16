# PhysX Collider: PhysX Collider properties

<a id="source-physx-collider-properties"></a>

Illustration: PhysX Collider component interface. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

****Collision Layer****
The collision layer given to this collider. See [Collision Layers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-layers.md) for details.

****Collides With****
The collision group whose layers this collider will collide with. See [Collision Groups](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-groups.md) for details.

****Trigger****
Marks this collider as a trigger. Rather than applying forces or reporting contact-point data, a trigger runs a fast overlap check only. Reach for this where a plain overlap between colliders does the job and you want to lighten PhysX computation.
Triggers don't support triangle meshes.
You can't pair Trigger Area components with PhysX Collider.

****Simulated****
With this on, the shape collider participates in the physics simulation.

****In Scene Queries****
With this on, raycasts, shapecasts, and overlap can query this shape collider.

****Offset****
The collider's local offset position, measured relative to the entity.

****Rotation****
The collider's local rotation about the **Offset** of the PhysX collider component.

****Physics Material - Library****
Picks the physics material library used by this collider.

****Physics Material - Mesh Surfaces****
Selects a material from the physics material library for this collider. Multiple materials can be assigned to one collider. See [Physics materials](../physics-materials/physics-material-properties.md) for details.

****Tag****
Applies a tag to this collider. Tags give script or code a fast way to identify components.

****Rest offset****
The total of two PhysX bodies' rest offset values is the gap at which they settle. **Rest offset** has to be smaller than **Contact offset**. Valid values rage from **-Infinity** to **50**.

****Contact offset****
Two PhysX bodies start generating contacts once they fall within the sum of their contact offset values. **Contact offset** has to be larger than **Rest offset**. Valid values rage from **0** to **50**.

****Shape****
The collider's shape, which can be a primitive shape or a physics asset.
For a primitive shape, pick **Box**, **Sphere**, or **Capsule**. See [Primitive colliders](static-phys-x-entities.md) for details.
For a physics asset, pick **Physics Asset**. See [Physics asset colliders](static-phys-x-entities.md) for details.

****PhysX Mesh** (Physics Asset shape)**
Attaches a physics asset to the collider. See [FBX Settings PhysX export](../../assets/fbx/fbx-settings-phys-x-export.md) for details.

Illustration: PhysX Collider component interface, Sphere. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

****Radius** (Sphere shape)**
A multiplier on the sphere collider's radius. The sphere primitive's size equals **Radius** times the largest entry in the **Scale** property of the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component.

Illustration: PhysX Collider component interface, Box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Dimensions** (Box shape)
The box collider's width, depth, and height.

Illustration: PhysX Collider component interface, Capsule. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Height** (Capsule shape)
The capsule primitive shape's height. A capsule's height property has to be at least double its radius property. As an example, a capsule with radius **5.0** has a minimum height of **10.0**.

**Radius** (Capsule shape)
The capsule primitive shape's radius. A capsule's radius property can't exceed half its height property. As an example, a capsule with height **10.0** has a maximum radius of **5.0**.

**Asset Scale**
Scales the collider shape on its own, apart from the entity.

**Physics Materials from Mesh**
With the **Physics Asset** shape chosen and **Physics Materials from Mesh** turned on, the mesh material's surface type drives the collider's physics material automatically. Should that surface type be absent from the **Physics Material - Library**, the **Physics Material - Mesh Surface** falls back to default. While this option is on, the collider **Mesh Surfaces** properties stay locked.

**Draw Collider**
Draws the collider in the viewport. On by default.

**Edit**
Turns on collider component mode so you can adjust the collider's properties in the viewport with manipulators.


Prerequisites: [owning PhysX Collider context](overview.md).
