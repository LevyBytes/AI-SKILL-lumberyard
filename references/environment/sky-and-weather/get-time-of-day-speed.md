# Get Speed: Get Speed, Inputs, Outputs

<a id="source-get-speed"></a> <a id="source-get-speed-1"></a> <a id="source-inputs-2"></a> <a id="source-outputs-2"></a>

Hands back the multiplier that scales how fast the time of day advances. Its units are hours per second, so a setting of `1` cycles through a full day in 24 seconds.

**Contents**
+ [Inputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-speed.md#get-speed-input)
+ [Outputs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/get-speed.md#get-speed-output)

![getspeed, getspeednode]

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
| Speed | Number | Current speed multiplier that determines how quickly the time of day changes. |
