# Setting Canvas Size in Preview: Setting Canvas Size in Preview

<a id="source-setting-canvas-size-in-preview"></a> <a id="source-setting-canvas-size-in-preview-1"></a>

Adjusting your game UI canvas size inside **UI Editor** **Preview** lets you see how the canvas might render at various screen resolutions and how interactive elements change state. Resizing in **Preview** has no bearing on the canvas size you author at—that's governed by the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-changing-size.md) itself.

Sizing the canvas in **Preview** comes in handy when you're targeting games that ship to devices with multiple resolutions. Across resolutions you can observe how an element's size and placement shift according to its **Transform2D** properties—anchors, offsets, and the **Scale to Device** settings. The [Transform2D Component](../components/transform2d-component.md) topic covers those **Transform2D** properties in more detail.

The toolbar's **Canvas scale** reports the scale the canvas is being shown at. Whenever the chosen **Preview canvas size** exceeds the viewport size, the canvas under preview is drawn shrunk down.
