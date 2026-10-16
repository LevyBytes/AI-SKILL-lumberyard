# Working with Layers

<a id="source-working-with-layers-creating-a-component-components-and-ebuses-components-and-ebuses-best-practices"></a> <a id="source-overview"></a> <a id="source-working-with-layers"></a> <a id="source-working-with-layers-1"></a> <a id="source-creating-a-layer"></a> <a id="source-modifying-a-layer"></a> <a id="source-layer-hierarchies"></a> <a id="source-adding-entities-to-a-layer"></a>

Lumberyard's layer system lets you split level data into separate files. By carving level content into pieces, it lets the members of a development team tackle different parts of a level at the same time.

A layer is really just a regular Lumberyard entity carrying a special editor-only layer component. In your game it shows up as an empty entity in the hierarchy. At export time the behavior you set up stays intact, and every entity in your level is rolled into the exported data.

**Topics**
+ Creating a Layer
+ Modifying a Layer
+ Adding Entities to a Layer
+ Saving a Layer
+ Recovering a Layer
+ Layer-Specific Components

### Creating a Layer

Once you have a layer, you can drop entities into it, which keeps your game's content organized. You might, say, put every character entity in one layer and all the vegetation in another.

**To create a layer**

1. From Lumberyard Editor, choose **Tools**, **Entity Outliner**.

1. In the **Entity Outliner**, right-click and choose **Create layer**.

1. With the layer picked in the **Entity Outliner**, tweak its properties over in the **Entity Inspector**.

### Modifying a Layer

Once a layer exists, you can change it — add entities, rearrange its hierarchy, tuck in nested layers, rename it, and more.

**To show a layer's context menu**

1. In the **Entity Outliner**, right-click the layer.

1. The context menu gives you the following.

The yellow-highlighted actions act on the selected layer, while the rest are ordinary context-menu actions that leave the selected layer alone.

The context-menu options listed below act on the selected layer.

### Layer Hierarchies

Layers can sit nested inside other layers, which is handy when you want to keep your level's entities organized. It works much like setting up parent-and-child entity hierarchies.

**Note**
A layer can't be made the child of a non-layer entity, and a layer can't be saved inside a slice.

Nesting layers lets you split a level into smaller, more manageable chunks. On a big level you might start with one vegetation layer, but a single vegetation layer means only one environment artist can edit it at a time. To let several artists work the vegetation at once, nest more layers inside the vegetation layer and hand each nested layer to a different artist. The result is a tidy hierarchy that keeps the game's structure running efficiently.

### Adding Entities to a Layer

A layer can hold freestanding (non-slice) entities as well as slices.

**To add an entity to a layer**
+ In the **Entity Outliner**, do one of the following:

1. Select and drag an entity onto a layer or somewhere inside the layer hierarchy.

1. Right-click an entity, hover over **Assign to layer**, and then pick a layer.
