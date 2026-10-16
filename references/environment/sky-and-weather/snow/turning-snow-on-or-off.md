# Snow: Snow, Turning Snow On or Off, Editing Snow Effects, Snow Component Properties

<a id="source-snow"></a> <a id="source-snow-1"></a> <a id="source-turning-snow-on-or-off"></a> <a id="source-editing-snow-effects"></a> <a id="source-snow-component-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

The **Snow** component lets you produce snowfall effects and lay patches of snow and ice across the terrain. A level can hold several **Snow** components on its entities, yet only one is ever in effect — whichever **Snow** component activated most recently wins, and that is the one Lumberyard renders.

Before the **Snow** component will work, the Snow gem has to be enabled. See [Snow Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-snow.md) for further detail.

Illustration: Add the Snow component to your entity to enable snow effects in your level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-snow.md)).

**Note**
When a level carries both a **Snow** and a **[Rain](../rain/turning-rain-on-or-off.md)** component, whichever activated last takes priority; running **Snow** and **Rain** at the same time is not possible.

**Contents**
+ [Turning Snow On or Off](turning-snow-on-or-off.md)
+ [Editing Snow Effects](turning-snow-on-or-off.md)
+ [Snow Component Properties](turning-snow-on-or-off.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-snow.md#component-snow-ebus-request)
  + [Example Snow Component Request Bus](ebus-request-bus-interface.md)

### Turning Snow On or Off

Inside Lumberyard Editor, snow is switched on or off by enabling or disabling **AI/Physics**, or by starting and stopping the game.

**To toggle snow effects on or off in Lumberyard Editor**
+ Do one of the following:
  + At the bottom right of the viewport, click **AI/Physics**.
  + Choose **Game**, **Enable Physics/AI**.
  + Press **Ctrl+P**.
  + Press **Ctrl+G** to enter gameplay mode. Press **Esc** to stop the game.

### Editing Snow Effects

Snow effects are editable only while the **AI/Physics** toggle is turned off.

**To edit snow effects**

1. Turn off **AI/Physics**.

1. Adjust the **Snow** component properties.

1. Turn **AI/Physics** back on. Once **AI/Physics** is reenabled, your edits show up in the viewport.

### Snow Component Properties

Illustration: Snow component properties to customize the snow effects in your level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-snow.md)).

These are the properties of the **Snow** component:

****

| Property | Description |
| --- | --- |
| Enabled | Controls whether snow effects are turned on. Default value: `True` |
| Radius | How far snow reaches across the surface. Default: `50` Valid values: `0` to `1600` |
| Snow Amount | How much snow covers the surface. Default: `10` Valid values: `0` to `100` |
| Frost Amount | How much frost covers the surface. Default: `1` Valid values: `0` to `100` |
| Surface Freezing | How strong the surface freezing effect is. Default: `1` Valid values: `0` to `100` |
| Snowflake Count | How many snowflakes get generated. Default: `100` Valid values: `0` to `10000` |
| Snowflake Size | How large the snowflakes are. Default: `2.5` Valid values: `0` to `100` |
| Brightness | How bright the snowflakes appear. Default: `3` Valid values: `0` to `100` |
| Gravity Scale | The scale put on the gravity acting on the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Wind Scale | The scale put on the wind acting on the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Turbulence | The turbulence applied to the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Turbulence Frequency | The turbulence frequency applied to the snowflakes. Default: `0.1` Valid values: `0` to `100` |
