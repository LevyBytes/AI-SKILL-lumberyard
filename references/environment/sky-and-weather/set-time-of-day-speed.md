# Set Speed: Set Speed, Set Sun Latitude, Set Sun Longitude, Enabling A Firewall ..., Overview, Set Speed, Inputs, Outputs

<a id="source-set-speed-set-sun-latitude-set-sun-longitude-enabling-a-firewall-"></a> <a id="source-overview"></a> <a id="source-set-speed"></a> <a id="source-set-speed-1"></a> <a id="source-inputs"></a> <a id="source-outputs"></a>

Sets the multiplier on how fast the current time of day advances, measured in hours per second.

For instance, set it to `0.0` and automatic time progression halts, though you're still free to move the time by hand with the **Set Time** node.

Set it to `1.0` and a full time-of-day cycle plays out in 24 seconds.

**Note**
For pacing that resembles real-world time, use a value of `0.0003`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Speed | Number | The speed multiplier that determines how quickly the time of day changes. Default value: `0` Valid values: `0.0` to `100.0` |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
