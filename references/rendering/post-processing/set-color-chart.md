# Set Color Chart: Set Color Chart, Inputs

<a id="source-set-color-chart"></a> <a id="source-set-color-chart-1"></a> <a id="source-inputs"></a>

Applies a color chart texture for color grading.

**Note**
The very first time you call this node, give it a default color chart or the fade won't behave; the **Set Color Chart** node treats that color chart as the starting point it fades from into the next one. Without a default color chart to fade out of, the node jumps straight to the first color chart no matter what fade time you set.
For an example script, see Example Set Color Chart Script.

**Contents**
+ Inputs
+ Creating a Color Chart
+ Console Variables for Color Charts

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Texture Name | String | The name of a color chart texture. For more information, see Finding the Texture Name. |
| Fade Time | Number | Number of seconds to fade into the color grading. |
