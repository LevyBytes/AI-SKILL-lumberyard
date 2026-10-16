# PhysX Terrain: PhysX Terrain, PhysX Terrain Component Properties, Creating a PhysX Terrain Collider

<a id="source-physx-terrain"></a> <a id="source-physx-terrain-1"></a> <a id="source-physx-terrain-component-properties"></a> <a id="source-creating-a-physx-terrain-collider"></a>

**Important**
The PhysX Terrain component and its documentation are legacy pieces kept around for compatibility. On new projects, use the **Legacy Terrain** level component along with the **PhysX Terrain** level component. See [Legacy Terrain level component](../environment/terrain-and-vegetation/legacy-terrain-level-component.md) for details.

The **PhysX Terrain** component writes out and stores the terrain as an asset loaded at runtime. Any game where physics meets the terrain needs the **PhysX Terrain** component. With it, you might build a terrain collider your entities can hit — picture a barrel that drops to the ground and rolls until it stops.

For more on working with PhysX components, see [Simulating physics behavior with the PhysX system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-intro.md).

**Topics**
+ [PhysX Terrain Component Properties](phys-x-terrain.md)
+ [Creating a PhysX Terrain Collider](phys-x-terrain.md)

### PhysX Terrain Component Properties

Illustration: PhysX Terrain component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-terrain.md)).

| Property | Description |
| --- | --- |
| Collision Layer | Sets which **Collision Layer** the terrain lives on. **Collision Layer** settings are configured in the **PhysX Configuration** window.  See [Configuring the PhysX System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration.md). |
| Collision Group | Sets the layer group the terrain collides within. **Collision Group** settings are configured in the **PhysX Configuration** window.  See [Configuring the PhysX System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration.md). |
| HeightField Asset | A read-only field naming the height field asset that holds the terrain. You can't change this property. |
| Terrain In Editor | When set, the terrain has physics while you edit. That lets you run raycasts in Lumberyard Editor and inspect them in the PhysX Visual Debugger. For more information, see [Debugger Configuration](debugger-configuration.md). |

### Creating a PhysX Terrain Collider

It's good practice to make a top-level entity in your level and give it the **PhysX Terrain** component. One entity carrying **PhysX Terrain** is all your level needs.

**To create a PhysX Terrain Collider**

1. From Lumberyard Editor, create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for details.

1. Give the entity a name, for instance *terrain*.

1. In the **Entity Inspector**, choose **Add Component** and pick a **PhysX Terrain** component. The terrain collider shows up in the viewport.
**Note**
The entity's **Transform** component is disregarded and has no bearing on where the terrain sits.

1. To let an entity interact with the terrain collider, build a dynamic entity so the two can interact. See [Creating a Dynamic PhysX Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md#example-creating-dynamic-game-entity) for details.

1. Once your dynamic entity exists, press **Ctrl**+**G** to enter gameplay mode. The dynamic entity drops and then strikes the terrain collider.

1. Press **Esc** to leave gameplay mode.

**Note**
Sometimes a large body crossing the terrain can drag down performance. To get around it, head into [World Configuration](global-configuration.md) and turn off **Persistent Contact Manifold**. Having done so, keep the colliders that cross the terrain small.
