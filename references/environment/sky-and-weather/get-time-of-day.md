# Get Time: Get Time, Inputs, Outputs

<a id="source-get-time"></a> <a id="source-get-time-1"></a> <a id="source-inputs-5"></a> <a id="source-outputs-5"></a>

Hands back the level's current time of day. The value is a decimal between `0.0` and `24.0` — for instance, `13.75` corresponds to 1:45 P.M., while either `0.0` or `24.0` marks 12:00 A.M.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-time.md#get-time-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-time.md#get-time-output)

![gettime gettimenode, gettimeofdaynode]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Time | Number | Time of day in hours. Default value: `0` Valid values: `0.0` to `24.0` |
