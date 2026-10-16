# Blast Family component: Blast Family component, Blast Family component properties

<a id="source-blast-family-component"></a> <a id="source-blast-family-component-1"></a> <a id="source-blast-family-component-properties"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **Blast Family** component switches on destruction simulation through the NVIDIA Blast library and lets you configure the simulation's properties. It pairs with the **Blast Family Mesh Data** component. This topic covers the **Blast Family** component's properties.

The [NVIDIA Blast gem](nvidia-blast-gem.md) supplies the **Blast Family** component.

For guidance on putting the **Blast Family** component to use, see [Simulated destruction with NVIDIA Blast](simulated-destruction-with-nvidia-blast.md).

### Blast Family component properties

**Blast Asset**
The blast asset to drive the destruction simulation.

**Blast Material**
A blast material drawn from the blast material library. Blast materials set how much damage assorted forces inflict on the bonds keeping a fractured asset together, and how much damage it takes to set off destruction. For more information, see [Specify destruction properties with Blast materials](specify-destruction-properties-with-blast-materials/create-blast-materials.md).

**Physics Material**
The physics material for the blast asset. Physics materials lay out physical traits such as friction.

**Collision Layer**
The collision layer for this **Blast Family**.

**Collides With**
The collision group whose layers this **Blast Family** collides with.

**Simulated**
When ticked, this **Blast Family**'s collision joins the PhysX simulation.

**In Scene Queries**
When ticked, this **Blast Family**'s colliders become reachable by scene queries.

**CCD Enabled**
When ticked, this **Blast Family** runs continuous collision detection. **CCD** helps keep collision detection accurate for fast-moving objects.

**Tag**
Assign a tag to this **Blast Family**. Tags make it easy to single out components from script or code.
