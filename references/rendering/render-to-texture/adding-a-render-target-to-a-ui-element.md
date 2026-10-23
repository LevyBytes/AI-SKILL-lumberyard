# Render to Texture: Adding a Render Target to a UI Element, Render to Texture Properties, EBus Request Bus Interface

<a id="source-adding-a-render-target-to-a-ui-element"></a> <a id="source-render-to-texture-properties"></a> <a id="source-ebus-request-bus-interface"></a>

The render target can also be assigned to an **Image** component on a UI element. As an example, you might make the render target show inside a button or other selectable object within a UI menu.

For more information, see [Visual Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-visual.md).

**Example**
A camera entity (**1**) is aimed at the **Render to Texture** entity (**2**), which carries a **Render to Texture** component. Here the **Texture name** is `$rendertarget`.

Illustration: Add the render target for the UI Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**To add a render target to a UI Image component**

1. Work through steps 1 through 6 of the earlier procedure. See [Adding the Render to Texture Component in a Scene](adding-the-render-to-texture-component-in-a-scene.md).

1. Within Lumberyard Editor, choose **Tools**, **UI Editor**.

1. In the **UI Editor**, make a new UI canvas or open an existing one.

1. Right-click the canvas and choose **New**, **Element from Slice Library**, **Image**.

1. On the **Image** component, open the **SpriteType** drop-down menu and pick **Render target**.

1. For **Render target name**, supply the same texture name used in the **Render to Texture** component, such as `$rendertarget`.

The UI **Image** component then shows the render target inside the **UI Editor**.
Illustration: Add the render target to the Render target name in an Image component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

### Render to Texture Properties

Illustration: Render to Texture component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

These are the properties exposed by the **Render to Texture** component.

****

| Name | Description |
| --- | --- |
| **Camera** | The entity holding a **Camera** component that supplies the view. Reference an entity that lacks a **Camera** component and only its position and orientation are taken from it.  Leave this empty and the property falls back to the entity that the **Render To Texture** component is attached to. |
| **Texture name** | The name of the texture being rendered into. Stick to the Lumberyard convention and begin the texture name with `$`. That is the marker Lumberyard uses for render targets. |
| **Max FPS** | The ceiling, in frames per second, on how often this view refreshes. |
| **Width** | The render texture's width, measured in pixels. |
| **Height** | The render texture's height, measured in pixels. |
| **Apply Gamma** | Turns on gamma correction for the texture. When the texture feeds a material shown in the main view, keep this off, since gamma already gets applied to the whole scene in post-processing.   As a best practice, when render targets are used in the UI, clear **Apply Gamma** and avoid selecting **Render Target sRGB** on the UI **[Image](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-image.md)** component. Should the texture look too dark, though, either property can be set. |
| **Alpha Mode** | The following values are available: **Opaque** turns off alpha output in the render target; **Depth Based** fills the render target's alpha channel from scene depth. |
| **Enable Ocean** | Turns on rendering of the ocean within the render target. |
| **Enable Terrain** | Turns on rendering of terrain within the render target. |
| **Enable Vegetation** | Turns on rendering of vegetation within the render target. |
| **Enable Shadows** | Turns on rendering of shadows within the render target. |
| **GSM LODs** | How many global shadow map levels of detail ([LOD]) are applied to the render to texture scene. Set this to `-1` to fall back on whatever the `e_GsmLodsNum` console variable is currently set to. |
| **GSM range** | The global shadow map range applied to the render to texture scene.  Set this to `-1` to fall back on the current `e_GsmRange` console variable value. |
| **GSM range step** | The global shadow map range step applied to the render to texture scene.  Set this to `-1` to fall back on the current `e_GsmRangeStep` console variable value. |
| **Antialiasing Mode** | The following values are available: **FXAA** applies fast approximate antialiasing (FXAA) while the scene renders to the render target; **None** turns antialiasing off. |
| **Display Debug Image** | Shows debug overlay images, but only inside Lumberyard Editor. |
| **Update in editor** | Lets the render target keep updating outside of game mode while you work in Lumberyard Editor. |

### EBus Request Bus Interface

The event bus (EBus) interface lets this component talk to other components across your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `GetTextureResourceId` | Retrieves the render target's resource ID.  A returned `-1` means the render target is not valid. | None | integer | Yes |
| `SetAlphaMode` | Assigns the render target's alpha mode. | `0` = Disabled `1` = Opaque `2` = Depth based | None | Yes |
| `SetCamera` | Chooses the entity carrying a **Camera** component to render from. | `EntityID` | None | Yes |
| `SetEnabled` | Switches rendering to the texture on or off. | `0` = Disable `1` = Enable | None | Yes |
| `SetMaxFPS` | Assigns the top refresh rate for this render target, expressed in frames per second. | `FPS` | None | Yes |
| `SetWriteGamma` | Switches gamma correction on or off. | `0` = Disable `1`= Enable | None | Yes |


Prerequisites: [owning Render to Texture context](adding-the-render-to-texture-component-in-a-scene.md).
