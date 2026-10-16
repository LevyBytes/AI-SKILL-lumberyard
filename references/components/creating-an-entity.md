# Creating an Entity: Creating an Entity

<a id="source-creating-an-entity"></a> <a id="source-creating-an-entity-1"></a>

[Entities] are the objects a player interacts with.

**To create an entity**
Do one of the following:
+ Inside the Lumberyard Editor viewport, right-click and pick **Create entity**. An entity appears at the cursor with a basic **[Transform](transform/component-properties.md)** component, which gives it a 3D position in the level.
+ Inside the [**Entity Outliner**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-outliner.md), right-click and pick **Create entity**. The entity appears at the center of your viewport.
+ Reach for the [**Asset Browser**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md) to spawn entities that already arrive configured the way that particular asset calls for.

For instance, dragging a `.cgf` mesh asset out of the **Asset Browser** and into the viewport prompts Lumberyard to create an entity, add a **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component, and bind the asset to that **Mesh** component. Particles, slices, and Lua scripts behave the same way.

**To assign entities to a parent entity**

1. In the viewport or the **Entity Outliner**, right-click and pick **Create entity**. This produces an empty entity that will serve as the parent.

1. Do one of the following:
   + In the **Entity Outliner**, drag the child entities and drop them onto the new parent entity.
   + Select one or more entities to act as children. In the **Entity Inspector**, on the **Transform** component, next to the **Parent Entity** property, click the picker icon [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) and then pick the parent entity out in the viewport.
   + Select one or more entities to act as children. From the **Entity Outliner**, drag the parent entity into the **Entity Inspector** and drop it underneath the **Transform** component, into the **Parent Entity** property.
