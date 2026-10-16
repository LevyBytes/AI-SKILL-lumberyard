# PhysX Force Region: Spline Follow, World Space, Creating a Force Region

<a id="source-spline-follow"></a> <a id="source-world-space"></a> <a id="source-creating-a-force-region"></a>

Pushes a force that steers entities along a spline. It runs on a proportional-derivative (PD) controller acting like a spring that slides down a spline. You might use it, for instance, to mimic a water slide.

**Note**
On the force region entity, if you adjust the **Scale** property of the **Transform** component, scaling has to stay uniform so the x, y, and z values are equal. Non-uniform scaling throws off how the spline traces the force's path.
The spline's end has to sit beyond the force region so entities can leave once they've followed it.

| Property | Description |
| --- | --- |
| **Damping Ratio** | Damps out the entity's vibration as it joins the spline.  Larger values damp it faster. At `1`, vibration around the spline dies down quickly. |
| **Frequency** | How often the entity vibrates once it joins the spline. |
| **Target Speed** | The speed the entity aims for while moving across the spline's nodes. A negative value flips the force to the opposite direction. |
| **Lookahead** | How far ahead, in meters, entities scan along their path toward a spline node.  **Lookahead** governs how far out entities search for the next node to steer at. Each physics simulation frame, the entity on the spline turns to realign with the node it found. With nodes packed closely, a smaller **Lookahead** lets entities spot the next one. With nodes spread out, a larger **Lookahead** lets entities spot the next one. |

#### World Space

Pushes a force in world space. World space force pays no attention to an entity's orientation. You might use it, for instance, to mimic gravity.

**Note**
For world space you can fix the direction so the force always pushes the way you want, no matter the colliding entity.

| Property | Description |
| --- | --- |
| **Direction** | Which way the force points in world space. |
| **Magnitude** | How much force is applied.  A negative value flips the force to the opposite direction. |

**Note**
Keep this in mind as you pick a force type:
With **Simple Drag**, you can't set the force direction. **Simple Drag** always runs counter to the entity's motion. **World Space**, by contrast, lets you set a direction, and it always acts that way no matter which way the entity moves.
**Linear Damping** sizes its force from the colliding entity's velocity and mass, ignoring shape. **Simple Drag**, by contrast, weighs the force region's **Region Density** together with the colliding entity's velocity and cross-section area.

### Creating a Force Region

You can set up a force region so that force is applied to another entity that wanders in.

**To create a PhysX Force Region component**

1. From Lumberyard Editor, create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for details.

1. Give the entity a name, for instance *ForceRegion*.

1. In the **Entity Inspector**, choose **Add Component** and pick a **PhysX Force Region** component.

1. Choose **Add Required Component** and pick the **PhysX Collider** component.

1. On the **PhysX Collider** component, do the following.

1. Turn on the **Trigger** property.

1. For **Shape**, choose a shape like **Box**.

1. On the **PhysX Force Region** component, do the following.

1. Turn on the **Visible** and **Debug Forces** properties.

1. For **Forces**, click the **+** icon, then for **Force Type** pick a force like **Local Space**.

1. For **Magnitude**, type a value like **20**.

Blue arrows show up on the entity marking the force's direction.
Illustration: Direction of the PhysX Force Region. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md)).

1. To send an entity into the force region, build a dynamic entity called *Sphere* and give it the **PhysX Collider** and **PhysX Rigid Body Physics** components. With those attached, the entity can take part in interactions alongside other PhysX entities.

1. (Optional) Attach a **Mesh** component, then point **Mesh asset** at something like a `primitive_sphere.cgf`.

1. Drag the **Sphere** entity into place above the force region.
Illustration: An entity entering the force region. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md)).

1. Once your dynamic entity exists, press **Ctrl**+**G** to enter gameplay mode.
**Example**

The sphere drops, hits the force region, and gets shoved back the other way as the force applies.
Illustration: PhysX Force Region component animation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md)).

1. Press **Esc** to leave gameplay mode.
**Note**
For PhysX debug visualizations, see [Debugging PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-physx.md).
For more on working with PhysX components, see [Simulating physics behavior with the PhysX system](../simulating-physics-behavior-with-the-phys-x-system.md).

Prerequisites: [owning PhysX Force Region context](component-properties.md).
