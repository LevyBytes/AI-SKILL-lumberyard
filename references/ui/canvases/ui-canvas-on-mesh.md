# UI Canvas on Mesh: UI Canvas on Mesh, UI Canvas on Mesh Component Properties

<a id="source-ui-canvas-on-mesh"></a> <a id="source-ui-canvas-on-mesh-1"></a> <a id="source-ui-canvas-on-mesh-component-properties"></a>

The **UI Canvas on Mesh** component lets you set a UI canvas onto a component entity out in the 3D world, where a player can interact with it through ray casts. Pair this component with the [**UI Canvas Asset Ref**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-ui-canvas-asset-ref.md) component.

For more on putting the **UI Canvas Asset Ref** component to use, see [Placing UI Canvases in the 3D World](placing-ui-canvases-in-the-3d-world.md).

### UI Canvas on Mesh Component Properties

These are the properties of the UI Canvas on Mesh component:

**Render target override**
In straightforward cases, you can leave this property empty. The UI canvas names a render target, and on the 3D mesh's material that same render target works as a texture name.
Turn to the **Render target override** property when you need two separate instances of one UI canvas that the user can drive into different states. The **UiIn3DWorld** level in the **Samples Project** demonstrates exactly this case.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-ui-canvas-on-mesh.md)
