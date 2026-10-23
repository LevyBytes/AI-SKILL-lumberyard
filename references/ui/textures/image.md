# Image: Image

<a id="source-image"></a> <a id="source-image-1"></a>

Add an **Image** component to an element to give it a color tint or texture.

**To see in-game examples of completed canvases with **Image** components**

1. In Lumberyard Editor, open the UiFeatures level inside the [Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-samples.md).

1. Hit **Ctrl+G** to enter play, then go to **Components**, then **Visual Components**, then **Image**.

There you can look at image types such as sliced, stretched, fixed, tiled, stretched to fit, and stretched to fill.

1. Hit **Esc** to leave the game.

To open these same canvases in the **UI Editor**, head to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Image` directory.

The canvases you can open are:
+ `ColorTest.uicanvas`
+ `ImageTypes.uicanvas`

Use the [UI Editor]'s **Properties** pane to set up the following settings for the **Image** component.

**Image Settings**

| Name | Description |
| --- | --- |
| SpriteType | Pick one of the following: **Sprite/Texture asset** shows the asset named in **Sprite path**; **Render target** shows the render target named in **Render target name**. |
| Sprite path | Hit the browse (**…**) icon to pick a suitable file. Beside **Sprite path**, the open-in (arrow) icon launches the [Sprite Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-sprite-editor.md). |
| Render target name | Type a render target name and press **Enter**. For more, see [Adding a Render Target to a UI Element](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-render-to-texture.md#adding-render-target-to-UI-element). |
| Index | The sprite sheet image index this component renders. |
| Color | Hit the color swatch to choose another color.  Appears only where the **SpriteType** reads **Sprite/Texture asset** and the image was configured as a sprite sheet through the [Sprite Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-sprite-editor.md). |
| Alpha | Drag the slider to pick an alpha value from **0** to **1**. |
| Image type | Pick one of the following:  **Stretched** stretches the texture with the element, ignoring aspect ratio; **Sliced** treats the texture as a 9-sliced sprite; **Fixed** keeps the texture pixel perfect; **Tiled** repeats the texture across the element; **Stretched to Fit** keeps the aspect ratio and scales until the texture fits; **Stretched to Fill** keeps the aspect ratio and scales until the texture fills the element. |
| Blend Mode | Pick one of the following:  **Normal** interpolates colors between elements using alpha; **Add** adds color values together, which lightens the result; **Screen** blends with the inverse source color for a lighter result; **Darken** takes the darker color channel; **Lighten** takes the lighter color channel. |
| Fill Type | Pick one of the following:  **None** shows the whole image; **Linear** fills by **Fill Amount** in a line from one edge to the opposite edge; **Radial** fills by **Fill Amount** through 360 degrees around the image center; **Radial Corner** fills by **Fill Amount** through 90 degrees around a corner; **Radial Edge** fills by **Fill Amount** through 180 degrees around the midpoint of an edge. |
| Fill Amount | How much of the image to fill, from `0.00` to `1.00`. |
| Fill Start Angle | The angle the fill starts at, in degrees clockwise from vertical. |
| Corner Fill Origin | The corner the image starts filling from. Pick one of the following: **Top Left**, **Top Right**, **Bottom Left** or **Bottom Right**. |
| Edge Fill Origin | The edge the image fills about (radial corner) or from (linear). Pick one of the following: **Left**, **Top**, **Right** or **Bottom**. |
| Fill Clockwise | When ticked, the image fills radially clockwise around the fill center. |
| Fill Center | When ticked, the center segment of a slice-resized sprite stays visible. |
