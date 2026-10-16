# PhysX Shape Collider: PhysX Shape Collider, PhysX Shape Collider properties, Complex polygon prism shapes

<a id="source-physx-shape-collider"></a> <a id="source-physx-shape-collider-1"></a> <a id="source-physx-shape-collider-properties"></a> <a id="source-complex-polygon-prism-shapes"></a>

Drawing on the shape definition that a **Shape** component supplies, the **PhysX Shape Collider** component builds NVIDIA PhysX simulation collider geometry. These Shape components work with the PhysX Shape Collider:
+  [Box](../../components/shapes-and-splines/shapes-cylinder-capsule-disk-box-sphere-compound/scaling-shapes.md)
+  [Capsule](../../components/shapes-and-splines/shapes-cylinder-capsule-disk-box-sphere-compound/capsule-shape-component-properties.md)
+  [Polygon Prism](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)
+  [Sphere](../../components/shapes-and-splines/shapes-cylinder-capsule-disk-box-sphere-compound/capsule-shape-component-properties.md)

**Note**
When the **PhysX Shape Collider** component sits on an entity alongside a supported Shape component, it yields a static (non-moving) entity. Making the entity dynamic (moving) also requires a [PhysX Rigid Body](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md) component.

The PhysX Shape Collider resembles the [PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md) component, but here are cases where you'd pick it instead:
+  Code or script elsewhere relies on the Shape component's shape data. Say the shape also bounds another volume, like an audio or fog volume, and you want the collider geometry and that volume to stay in sync.
+  You want a Shape component, such as [Polygon Prism Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md), that PhysX Collider doesn't offer.
+  You already have Shape components and would rather not migrate them onto PhysX Collider components.

Compared with the PhysX Collider component, the PhysX Shape Collider component carries a few limits:
+  Each entity supports just one Shape component and therefore only one PhysX Shape Collider component. You can still place any number of PhysX Collider components on that same entity, though.
+  You can't offset the PhysX Shape Collider component's position and rotation away from the entity position.

Using the PhysX Shape Collider component means turning on the [PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx.md) gem in your project.

For more information, see [Simulating physics behavior with the PhysX system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-intro.md).

**Topics**
+ [PhysX Shape Collider properties](properties.md)
+ [Complex polygon prism shapes](properties.md)
+ [Colliders as triggers](colliders-as-triggers.md)

### PhysX Shape Collider properties

Illustration: PhysX Shape Collider component interface. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-shape-collider.md)).

****Collision Layer****
The collision layer given to this shape collider. See [Collision Layers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-layers.md) for details.

****Collides With****
The collision group whose layers this shape collider will collide with. See [Collision Groups](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-groups.md) for details.

****Trigger****
With this on, the shape collider acts as a trigger. Rather than applying forces or reporting contact-point data, a trigger runs a fast overlap check only. Reach for this where a plain overlap between colliders does the job and you want to lighten PhysX computation.
Trigger Area components are legacy and can't be paired with PhysX Shape Collider.

****Simulated****
With this on, the shape collider participates in the physics simulation.

****In Scene Queries****
With this on, raycasts, shapecasts, and overlap can query this shape collider.

****Physics Material - Library****
Picks the physics material library used by this shape collider.

****Physics Material - Mesh Surfaces****
Selects a material from the physics material library for this shape collider.

****Tag****
Applies a tag to this shape collider. Tags give script or code a fast way to identify components.

****Rest offset****
The total of two PhysX bodies' rest offset values is the gap at which they settle. **Rest offset** has to be smaller than **Contact offset**. Valid values rage from **-Infinity** to **50**.

****Contact offset****
Two PhysX bodies start generating contacts once they fall within the sum of their contact offset values. **Contact offset** has to be larger than **Rest offset**. Valid values rage from **0** to **50**.

****Draw collider****
Draws this shape collider in the viewport. On by default.

### Complex polygon prism shapes

The [Polygon Prism Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md) gets split automatically into convex pieces, so polygon prisms can serve as dynamic rigid bodies or as triggers in PhysX. That split refreshes on its own whenever you edit the polygon prism's vertices.

Illustration: A complex polygon prism can't be converted to convex geometry. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-shape-collider.md)).

Edit the vertices until the polygon prism stops being a simple polygon — for example, until it self-intersects — and the prism can no longer be carved into convex pieces. The Editor Console then shows an error, like the one below.

Illustration: A complex polygon prism console error. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-shape-collider.md)).
