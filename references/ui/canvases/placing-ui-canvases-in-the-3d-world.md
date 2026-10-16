# Placing UI Canvases in the 3D World

<a id="source-placing-ui-canvases-in-the-3d-world-using-texture-atlases-to-reduce-ui-draw-calls-configuring-font-rendering-quality-using-automerged-wind-bending-effects-"></a> <a id="source-overview"></a> <a id="source-placing-ui-canvases-in-the-3d-world"></a> <a id="source-placing-ui-canvases-in-the-3d-world-1"></a>

Rather than confining a UI canvas to screen space, you can attach it straight onto an object out in the 3D world. The trick is to render the canvas into a texture and then apply that texture through a material on a 3D mesh.

Any material on any kind of entity will happily display a texture that a UI canvas renders. That said, when players need to click or otherwise interact with the canvas out in the world, a component entity is mandatory.

For a working demonstration of a canvas attached to a 3D object, load the **UiIn3DWorld** level that ships with the Samples Project.

Run through every step below when the canvas has to be interactive. When interaction isn't needed, stop after step 5.

**To place a UI canvas on an object in the 3D world**

1. [Create your UI canvas file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-creating-canvases.md). Within the [canvas properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-canvas-properties.md), tick **Render to texture** and type a name into the **Render target** text box. The name is yours to choose, though convention prefixes it with `$` so it stands apart from other texture assets.

1. Within the level, build a [component entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md).

1. Using the **Entity Inspector**, [add to this component entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-adding-components.md) a **UI Canvas Asset Ref**, which names the canvas and can optionally auto-load it when the level loads.

1. Over in the [**Material Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-surface-types.md), make a material that draws on the render target texture your canvas produces. Beneath **Texture Maps**, set the texture file name for **Diffuse**.

1. Attach a [Mesh](../../rendering/mesh.md) component to the component entity and pick the mesh asset you want your canvas mapped onto. Point the **Material override property** at the material you just made.

1. Attach both a **[Mesh Collider]** and a **Static Physics** component. This entity needs physics because a ray cast maps a mouse or touch input onto the corresponding spot on the UI canvas in the world.

1. Attach a **UI Canvas on Mesh** component. Fill in a canvas name under the **Render target override** property when you want several instances of the canvas loaded on different meshes showing distinct states; otherwise leave it empty.
