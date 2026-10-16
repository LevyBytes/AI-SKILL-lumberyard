# Set Time: Set Time, Inputs, Outputs

<a id="source-set-time"></a> <a id="source-set-time-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Assigns a value to the time of day system's clock. Times are given as decimals running from `0.0` to `24.0` — `13.75`, for example, stands for 1:45 P.M., while `0.0` or `24.0` stands for 12:00 A.M. Once you've set it, the time of day keeps moving along at whatever the speed setting dictates.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Time | Number | Time of day in hours. Default value: `0` Valid values: `0.0` to `24.0` |
| Force Update | Boolean | If `true`, the entire sky updates immediately in the current frame; otherwise, the sky is rendered across several frames. Default value: `False` |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
