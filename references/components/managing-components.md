# Managing Components: Managing Components, Debugging Physx, Anatomy Of A Slice, Working With Dynamic Slices ..., Overview, Managing Components

<a id="source-managing-components-debugging-physx-anatomy-of-a-slice-working-with-dynamic-slices-"></a> <a id="source-overview"></a> <a id="source-managing-components"></a> <a id="source-managing-components-1"></a>

The context menu inside the **Entity Inspector** also lets you remove, copy, and reorder an entity's components.

**To manage components from the context menu**

1. Select the entity in the **Entity Outliner** or in the viewport.

1. In the **[Entity Inspector](entity-inspector.md)**, right-click the component (or click the menu button in its header) and then choose one of these:
   + **Add component** – Add a component to the entity
   + **Delete component** – Remove a component from an entity
   + **Cut component** – Cut a component from one entity and paste it onto a different entity
   + **Copy component** – Copy a component and then paste it onto the same entity, which creates a duplicate component that you can customize
   + **Paste component** – Copy a component and then paste it onto a different entity
   + **Enable component** – Make a component available
   + **Disable component** – Make a component unavailable
   + **Move component up** – Move a component up the list
   + **Move component down** – Move a component down the list
   + **Move component to top** – Move a component to the top of the list
   + **Move component to bottom** – Move component to the bottom of the list

Dragging individual components also works for arranging them however you like. Order the components on an entity in whatever way makes sense to you; the custom order is stored with the level. Component order has no bearing on how a component behaves.
**Note**
The **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component is added to an entity automatically and cannot be relocated within the component list.
Certain actions are grayed out depending on context. For instance, with nothing copied, you cannot paste a component.
