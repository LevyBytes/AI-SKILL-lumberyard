# Set Input Color: Set Input Color, Inputs, Outputs

<a id="source-set-input-color"></a> <a id="source-set-input-color-1"></a> <a id="source-inputs-2"></a> <a id="source-outputs-2"></a>

Assigns a color to an input parameter's value. Every color channel, alpha included, is treated as floating point. Pair this node with the `Float4` substance data type.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused.
And if the input parameter is an `integer` type, whatever numbers you give are rounded down to the closest whole value (for instance, `4.7` becomes `4`). So setting a `Float4` from a 50% gray opaque color yields (`0.5`, `0.5`, `0.5`, `1.0`), whereas setting an `Integer4` from that same color yields (`0`, `0`, `0`, `1`).

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Color | Color | The new value to specify. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
