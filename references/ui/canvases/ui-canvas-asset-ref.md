# UI Canvas Asset Ref: UI Canvas Asset Ref, UI Canvas Asset Ref Component Properties

<a id="source-ui-canvas-asset-ref"></a> <a id="source-ui-canvas-asset-ref-1"></a> <a id="source-ui-canvas-asset-ref-component-properties"></a>

The **UI Canvas Asset Ref** component is how you tie a UI canvas to a component entity within a level.

Once a UI canvas asset ref component is set up, you are able to:
+ Choose whether the UI canvas loads on its own when the level loads
+ Reference the UI canvas from the Script Canvas tied to it by using the **UI Canvas Asset Ref** Script Canvas nodes.

Pair this component with the [**UI Canvas on Mesh**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-ui-canvas-on-mesh.md) component when you want a UI canvas sitting on a 3D mesh that a player can interact with.

For more on putting the **UI Canvas Asset Ref** component to use, see [Placing UI Canvases in the 3D World](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-placing-canvases-3d.md).

### UI Canvas Asset Ref Component Properties

These are the properties of the **UI Canvas Asset Ref** component:

**Canvas pathname**
The relative pathname pointing to the UI canvas asset file.

**Load automatically**
When selected, the canvas loads on its own as this component entity loads — usually when the level loads.
