# Working with Layers: Saving a Layer, Recovering a Layer, Layer-Specific Components

<a id="source-saving-a-layer"></a> <a id="source-recovering-a-layer"></a> <a id="source-layer-specific-components"></a>

Within the level data, the component entity system keeps track of which layers exist and how they nest. Whenever you add or remove a layer, save the level before you make further changes. Skip that save and your layers and their contents won't reload correctly the next time you open the level.

Lumberyard writes layers out as `.layer` files under the `level_name/layers` directory. A layer's file is saved as `layer_name.layer`. For a layer nested inside another, the parent layer's name is tacked onto the front of the filename.

While a layer holds unsaved edits, an asterisk (*) sits beside its name. Saving the level or the layer clears that asterisk.

Layer names that share a hierarchy level must each be unique. When two layers on the same level carry identical names, a warning (**!**) shows up, and saving stays blocked until one of them gets renamed.

**To save your level and all layers**
+ From Lumberyard Editor, choose **File**, **Save** or press **Ctrl+S**.

**To save specific layers only**

1. Select the layer you want to save, or hold **CTRL** and pick several layers.

1. In the **Entity Outliner**, right-click the selection and choose **Save**.

### Recovering a Layer

Delete a layer from a level in Lumberyard Editor and you can still bring it back.

**To reimport a deleted layer**

1. With a file browser, copy the layer file you want to recover onto your desktop, for example `level_name\layer\layer_name.layer`.

1. In Lumberyard Editor, make a new layer in your level and give it the same name as the one you deleted.

1. Save the level and close Lumberyard Editor.

1. Copy the layer file off your desktop into Lumberyard's layer directory, for example `level_name/layers`.

1. Rename that copied layer file so it matches and replaces the layer you just created in Lumberyard Editor.

1. Open the level again. The layer you created now picks up the recovered layer data.

### Layer-Specific Components

A layer is just an entity with special rules, so you can attach layer-specific components to it. Lumberyard ships with no layer-specific components by default, but you can roll your own — for instance, dedicated layer components for streaming or for tags.

A given component can live in only one context menu. By default, Lumberyard offers the **Game**, **System**, and **Layer** contexts for components.

To try building a layer-specific component, edit the **Comment** component.

**To modify the Comment component**

1. In a text editor, open the `EditorCommentComponent.cpp` file.

1. Switch the `AZ_CRC` attribute to **Layer** and remove the CRC value.

1. Save the file.

1. In Lumberyard Editor, attach the **Comment** component to a layer.


Prerequisites: [owning section or bus context](creating-a-layer.md).
