# ScreenFader EBuses

<a id="source-screenfader-ebuses"></a> <a id="source-screenfader-ebuses-1"></a> <a id="source-screenfaderrequestbus-fadeout"></a> <a id="source-screenfaderrequestbus-fadein"></a> <a id="source-screenfaderrequestbus-settexture"></a> <a id="source-screenfaderrequestbus-setscreencoordinates"></a> <a id="source-screenfaderrequestbus-getcurrentcolor"></a> <a id="source-screenfadernotificationbus-onfadeoutcomplete"></a> <a id="source-screenfadernotificationbus-onfadeincomplete"></a> <a id="source-screenfadermanagementrequestbus-getnumfaderids"></a>

Supplies the Lua scripting counterpart to the **[Screen Fader](screen-fader.md)** node found in **Script Canvas**.

For more about working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Contents**
+ [ScreenFaderRequestBus FadeOut](screen-fader-ebuses.md)
+ [ScreenFaderRequestBus FadeIn](screen-fader-ebuses.md)
+ [ScreenFaderRequestBus SetTexture](screen-fader-ebuses.md)
+ [ScreenFaderRequestBus SetScreenCoordinates](screen-fader-ebuses.md)
+ [ScreenFaderRequestBus GetCurrentColor](screen-fader-ebuses.md)
+ [ScreenFaderNotificationBus OnFadeOutComplete](screen-fader-ebuses.md)
+ [ScreenFaderNotificationBus OnFadeInComplete](screen-fader-ebuses.md)
+ [ScreenFaderManagementRequestBus GetNumFaderIDs](screen-fader-ebuses.md)

### ScreenFaderRequestBus FadeOut

Kicks off a fade out toward a solid color.

****

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | The color to fade out to. How the **Color** property gets used hinges on the **Use Current Color** value and on whether the transition is a fade in or fade out. |
| duration | Float | Length of the fade out, in seconds. |
| useCurrentColor | Boolean | Set true and the fade overlay carries on from the current color; set false and it opens fully transparent.**Current Color** is the color the fader renders, alpha channel included, and is usually whatever color was left behind by earlier fading. The [Color Property Behavior](screen-fader.md) table lists the color values that blend to form the fading transition. |
| updateAlways | Boolean | Keeps fading going even while the game is paused. |

### ScreenFaderRequestBus FadeIn

Kicks off a fade in toward a solid color.

****

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | The color to fade through. Disregarded when **Use Current Color** is true. |
| duration | Float | Length of the fade, in seconds. |
| useCurrentColor | Boolean | Set true and the fade overlay carries on from the current color; set false and it opens from the target color. |
| updateAlways | Boolean | Keeps fading going even while the game is paused. |

### ScreenFaderRequestBus SetTexture

Assigns a texture to the fade overlay.

****

| Parameter | Type | Description |
| --- | --- | --- |
| textureName | String | The name of a texture to fade from or to. Pass an empty string to clear the texture. For more, see [Finding the Texture Name](../materials-and-textures/finding-the-texture-name.md). |

### ScreenFaderRequestBus SetScreenCoordinates

Sets where on screen the fade overlay gets drawn.

****

| Parameter | Type | Description |
| --- | --- | --- |
| screenCoordinates | Vector4 | Sets the screen coordinates (left, top, right, and bottom) where the fade overlay is drawn.  Full screen (`0`, `0`, `1`, `1`) is the default. |

### ScreenFaderRequestBus GetCurrentColor

Hands back the fade overlay's current color.

### ScreenFaderNotificationBus OnFadeOutComplete

A callback function invoked once fading out has finished.

### ScreenFaderNotificationBus OnFadeInComplete

A callback function invoked once fading in has finished.

### ScreenFaderManagementRequestBus GetNumFaderIDs

Hands back how many fader IDs are available. That count isn't necessarily the number of faders that have been created.
