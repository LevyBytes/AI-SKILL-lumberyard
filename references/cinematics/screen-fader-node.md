# Screen Fader Node: Screen Fader Node

<a id="source-screen-fader-node"></a> <a id="source-screen-fader-node-1"></a>

The **Screen Fader** node lets you fade a scene's screen in and out.

**To add a Screen Fader node in the Track View**

1. Within the Track View, right-click the sequence (top node) or the **Director** node in the tree as appropriate, then choose **Add Screen Fader**.

1. Click the **Fader** key beneath the **ScreenFader** node.

1. Double-click to drop the key onto its highlighted timeline row.

1. Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

**Screen Fader Node Key Properties**

| Property | Description |
| --- | --- |
| Type | Picks either FadeIn or FadeOut values. |
| ChangeType | For this transition type, one of the following can be specified:  **Cubic Square**, **Linear**, **Sinus Curve**, **Square** or **Square Root**. |
| Color | Picks the RGB value the fade uses. |
| Duration | Picks how long the screen takes to fade in or out. |
| Texture | Picks a texture file to lay over the screen as an overlay. An alpha texture often serves effects such as dirt or blood. The texture multiplies against the color value, letting you animate the brightness across the fade. |
| Use Current Color | Skips the Color property and takes the color from the previous key instead. |
