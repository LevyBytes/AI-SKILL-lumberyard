# UI Canvas Proxy Ref: UI Canvas Proxy Ref, UI Canvas Proxy Ref Component Properties

<a id="source-ui-canvas-proxy-ref"></a> <a id="source-ui-canvas-proxy-ref-1"></a> <a id="source-ui-canvas-proxy-ref-component-properties"></a>

The UI Canvas Proxy Ref component lets you link a component entity in a level to a different component entity that is already running a UI canvas. Pair this component with the [**UI Canvas on Mesh**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-ui-canvas-on-mesh.md) component when you want to put a UI canvas onto a 3D mesh that a player can interact with at several spots across the 3D world.

Reaching for this component is usually a special case, since it allows the same UI canvas to be shown on multiple entities throughout the 3D world. Thanks to the **UI Canvas Proxy Ref** component, the component entity it sits on can behave as though it carried a [**UI Canvas Asset Ref**](ui-canvas-asset-ref.md) component, all without loading a second copy of the UI canvas. The upshot: interact with the UI canvas on one 3D object and the second 3D object reflects those very same changes.

For a worked example of the **UI Canvas Proxy Ref** component in action, open the **UiIn3DWorld** level inside the **Samples Project**.

The picture below presents three entities sharing one loaded canvas. The curved plane entity carries a **UI Canvas Asset Ref** component, while the egg and the sphere each carry **UI Canvas Proxy Ref** components:

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-ui-canvas-proxy-ref.md)

### UI Canvas Proxy Ref Component Properties

These are the properties of the UI Canvas Proxy Ref component:

**Canvas Asset Ref entity**
Click the picker (the hand icon) to choose the component entity you want to mirror. Whatever you pick has to carry the **UI Canvas Asset Ref** component.
