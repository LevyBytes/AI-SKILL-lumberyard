# Set Input Vector3: Set Input Vector3, Inputs, Outputs

<a id="source-set-input-vector3"></a> <a id="source-set-input-vector3-1"></a> <a id="source-inputs-6"></a> <a id="source-outputs-6"></a>

Assigns a Vector3 to an input parameter's value. The substance data types it's meant for are `Float3` and `Integer3`.

Should the input parameter be an `integer` type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused, and when it carries more, those extra dimensions are given a value of `0`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Vector3 | Vector3 | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
