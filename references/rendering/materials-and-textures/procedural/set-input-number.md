# Set Input Number: Set Input Number, Inputs, Outputs

<a id="source-set-input-number"></a> <a id="source-set-input-number-1"></a> <a id="source-inputs-3"></a> <a id="source-outputs-3"></a>

Assigns a number to an input parameter's value. The substance data types it's meant for are `Float1` and `Integer1`.

Should the input parameter be an integer type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries extra dimensions, those dimensions are given a value of `0`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Number | Number | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
