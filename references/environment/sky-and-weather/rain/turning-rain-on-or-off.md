# Rain: Rain, Turning Rain On or Off, Editing Rain Effects, Rain Component Properties

<a id="source-rain"></a> <a id="source-rain-1"></a> <a id="source-turning-rain-on-or-off"></a> <a id="source-editing-rain-effects"></a> <a id="source-rain-component-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Reach for the **Rain** component to add rain, puddles, and ripples across the terrain. A level can hold several **Rain** components, yet only one is ever active; whichever **Rain** component switched on most recently wins, and Lumberyard renders that one.

Switching on the **Rain** component means enabling the Rain gem first. For more information, see [Rain Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-rain.md).

Illustration: Add the Rain component to your entity to enable rain effects in your level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-rain.md)).

**Note**
With both a **[Snow](../snow/turning-snow-on-or-off.md)** and a **Rain** component in your level, whichever switched on last wins; you can't run **Snow** and **Rain** together.

**Contents**
+ [Turning Rain On or Off](turning-rain-on-or-off.md)
+ [Editing Rain Effects](turning-rain-on-or-off.md)
+ [Rain Component Properties](turning-rain-on-or-off.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-rain.md#component-rain-ebus-request)
  + [Request Bus Example Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-rain.md#rain-ebus-example-script)

### Turning Rain On or Off

In Lumberyard Editor you switch rain on or off by toggling **AI/Physics** or by starting and stopping the game.

**To toggle rain effects on or off in Lumberyard Editor**
+ Do one of the following:
  + Down in the viewport's bottom-right corner, click **AI/Physics**.
  + Choose **Game**, **Enable Physics/AI**.
  + Press **Ctrl+P**.
  + Hit **Ctrl+G** for gameplay mode, then **Esc** to halt the game.

### Editing Rain Effects

Rain effects can only be edited while the **AI/Physics** toggle is off.

**To edit rain effects**

1. Turn off **AI/Physics**.

1. Adjust whichever **Rain** component properties you like.

1. Turn **AI/Physics** back on, and your edits appear in the viewport.

### Rain Component Properties

Illustration: Rain component properties to customize the rain effects in your level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-rain.md)).

These are the properties on the **Rain** component:

****

| Property | Description |
| --- | --- |
| Enabled | Sets whether rain effects run. Default value: `True` |
| **Use VisArea** | Sets whether rain shows up while the player stands inside a visible area.  For more information, see the **[VisArea](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vis-area.md)** component. Default value: `False` |
| Disable Occlusion | Sets whether objects skip rainfall effects. Turning on the **Rain occluder** parameter in an object's **Mesh** component keeps rain from touching it.  For more information, see [Mesh Component: Advanced Options](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md#static-mesh-properties-advanced). Default value: `False` |
| Radius | How wide the area is where puddles form. Rain still hits the screen past the set radius. Default value: `10000` Valid values: `0` to `10000` |
| Amount | How much rain and other effects the **Rain** component produces. Default value: `1` Valid values: `0` to `100` |
| Diffuse Darkening | How much darkening lands on the surfaces rain touches. Default value: `0.5` Valid values: `0` to `1` |
| The **Rain** component carries the following raindrop options. |  |
| Amount | How many raindrops there are. Default: `0.5` Valid values: `0` to `100` |
| Speed | How fast the raindrops fall. Default: `1.0` Valid values: `0` to `100` |
| Lighting | How bright the raindrops are. Default: `1.0` Valid values: `0` to `100` |
| The **Rain** component carries the following puddle options. |  |
| Amount | The depth and brightness of rain puddles. Default: `1.5` Valid values: `0` to `10` |
| Mask Amount | The strength of the puddle mask. At `1`, puddles of rain form among patches of land. Default: `1` Valid values: `0` to `1` |
| Ripple Amount | The strength and frequency of ripples in the rain puddles. Default: `2` Valid values: `0` to `100` |
| Splashes Amount | The strength and frequency of the splashes raindrops make. Default: `1.3` Valid values: `0` to `1000` |
