# Setting Sun Parameters and Console Variables: Setting Sun Parameters and Console Variables

<a id="source-setting-sun-parameters-and-console-variables"></a> <a id="source-setting-sun-parameters-and-console-variables-1"></a>

You get to specify how the sun shows up in the daytime sky.

**To set sun parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Sun**, tune the [Sun Parameters](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sky-tod-parameters.md#sun-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.

You also get to specify how the sun is rendered in the daytime sky.

**To set console variables for sun rendering behavior**

1. From Lumberyard Editor, in the **Console** pane, click the icon at the bottom left.

1. Within the **Console Variables** window, look up and set the console variables below to govern how the sun renders. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for more details.

   | Console variable | Description |
   | --- | --- |
   | `e_Sun` | Turns the sun's light source off (`0`) or on (`1`). |
   | `e_SunAngleSnapDot` | Refreshes the cached sun direction when the dot product of the cached and real-time sun directions falls below this value. |
   | `e_SunAngleSnapSec` | Seconds between refreshes of the cached sun direction. |
   | `e_SkyUpdateRate` | Share of a full dynamic sky update computed each frame, from `0` to `100`. When the Time of Day Editor speed is above `0`, it governs how smoothly the sun crosses the sky; higher values can cost rendering performance. |
