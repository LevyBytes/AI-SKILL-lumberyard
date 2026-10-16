# Screen Fader: Screen Fader, Inputs, Color Property Behavior, Outputs

<a id="source-screen-fader"></a> <a id="source-screen-fader-1"></a> <a id="source-inputs"></a> <a id="source-color-property-behavior"></a> <a id="source-outputs"></a>

Drives fading the screen to a color, a texture, or both. You might reach for this node to script cinematic transitions — fading to black or fading to a loading-screen texture, say. The fade itself is a screen overlay drawn over the top of the scene, and you can resize and reposition that overlay to something smaller than full screen, which comes in handy for laying letter boxes across the top and bottom of the screen. Pair custom positioning with a texture and this node becomes a fast way to frame the picture with decorative borders.

To work with the **Screen Fader** node from the Track View, see [Screen Fader Node](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-nodes-screen-fader.md).

**Topics**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/screen-fader-node.md#screen-fader-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/screen-fader-node.md#screen-fader-output)
+ [ScreenFader EBuses](screen-fader-ebuses.md)

Illustration: screenfader, screenfadernode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/screen-fader-node.md)).

**Example**
In the script below, the screen fades in, then out, and then in once more.

Illustration: Use the Screen Fader node to fade the screen in and out to black. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/screen-fader-node.md)).

**Example**
Watch the following screen fading during a game.

Illustration: Use the Screen Fader node to fade the screen. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/screen-fader-node.md)).

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Fade Out | Event | Kicks off a fade out toward a color or texture. |
| Fade In | Event | Kicks off a fade back in from a color or texture. |
| Fader Id | Number | Names which fader to use, so you can keep separate settings and/or stack fades on top of one another. |
| Fade In Time | Number | How many seconds the fade in takes. |
| Fade Out Time | Number | How many seconds the fade out takes. |
| Color | Color | The color to fade to and from; the alpha channel is disregarded.How this property gets used hinges on the Use Current Color value and on whether the transition is a fade in or fade out. |
| Use Current Color | Boolean | Set true to keep using the current color for the fade overlay. How the **Color** property gets used hinges on the **Use Current Color** value and on whether the transition is a fade in or fade out. **Current Color** is the color the fader renders, alpha channel included, and is usually whatever color was left behind by earlier fading. The [Color Property Behavior](screen-fader.md) table in the next section lists the color values that blend to form the fading transition. |
| Texture Name | String | (Optional) The name of a texture to fade from or to. Leave this empty to fade with solid colors only.  For more, see [Finding the Texture Name](../materials-and-textures/finding-the-texture-name.md). |
| Update Always | Boolean | Keeps fading going even while the game is paused. |
| Screen Coordinates | Vector4 | Sets the screen coordinates (left, top, right, and bottom) where the fade overlay is drawn. Full screen (`0`, `0`, `1`, `1`) is the default. |

### Color Property Behavior

The actual color values that blend to produce the fading transition are shown in the table below.
+ **Fading** – Whether a fade-in or fade-out effect was set off.
+ **Use Current Color** – The node's **Use Current Color** input setting.
+ **Start Color** – The color used to render the overlay as the transition begins.
+ **Final Color** – The color used as the transition ends.
+ **Color** – The node's **Color** input setting.
+ **Current Color** – The color the fader actively renders, alpha channel included, which is usually whatever color was left behind by earlier fading.

| Fading | Use Current Color Input | Start Color | Final Color |
| --- | --- | --- | --- |
| In | true | **Current Color** | Current Color with Alpha=0 |
| In | false | **Color** input with Alpha=1 | Color input with Alpha=0 |
| Out | true | **Current Color** | Current Color with Alpha=1 |
| Out | false | **Color** input with Alpha=0 | Color input with Alpha=1 |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Fade Out Complete | Event | Sent once the fade out finishes. |
| Fade In Complete | Event | Sent once the fade in finishes. |
| Current Color | Color | Puts out the current value of the fade overlay color. |

**Note**
Most **Script Canvas** graphics features carry over to Lua. **ScreenFader**, however, exists as a single node in **Script Canvas** but as an EBus in Lua. For more, see [ScreenFader EBuses](screen-fader-ebuses.md).
