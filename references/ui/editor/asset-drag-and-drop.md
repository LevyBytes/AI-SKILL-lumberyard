# Asset Drag and Drop: Asset Drag and Drop

<a id="source-asset-drag-and-drop"></a> <a id="source-asset-drag-and-drop-1"></a>

Existing assets can be dragged out of the **[Asset Browser](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)** and dropped onto the **UI Editor's** viewport, hierarchy pane, properties pane, or even an individual property field. It's a handy shortcut for spinning up new entities and assets to use in the **UI Editor**.

**Dragging assets associated with components**
+ Any asset tied to a component — a Script Canvas file or a Lua script file, for instance — can be dropped onto the **UI Editor** viewport or hierarchy pane.

Dropping an asset from the **Asset Browser** onto the *viewport* makes the **UI Editor**:
  + Create a fresh entity wherever the cursor is.
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

Dropping an asset from the **Asset Browser** onto the *hierarchy pane* makes the **UI Editor**:
  + Create a new entity as the child of an existing parent — unless you drop directly onto an entity, in which case the component is simply added to that entity and no new one is made. Hold **Shift** during the drop to bypass this, which instead creates a new entity as a child of the existing one.
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

Dropping an asset from the **Asset Browser** onto the *properties pane* makes the **UI Editor** do the following to every selected entity:
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

**Dragging UI slice assets**
+ Any slice asset made up solely of UI entities can be dropped onto the **UI Editor** viewport or hierarchy pane.

Dropping a UI slice asset from the **Asset Browser** onto the *viewport* makes the **UI Editor**:
  + Spawn a new entity from the dragged slice right where the cursor is.

Dropping a UI slice asset from the **Asset Browser** onto the *hierarchy pane* makes the **UI Editor**:
  + Spawn a new entity from the dragged slice as a child of an existing parent, matching wherever you dropped it in the hierarchy.

**Dragging UI Canvas assets**
+ Pull UI Canvas assets from the **Asset Browser** over to the **UI Editor**, which opens them up for editing.

**Dragging assets to property fields**
+ To set an asset on a component's property, drop it from the **Asset Browser** straight onto that component's asset property field over in the properties pane.
