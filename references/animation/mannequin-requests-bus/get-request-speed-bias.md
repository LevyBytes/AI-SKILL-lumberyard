# MannequinRequestsBus: GetRequestSpeedBias, SetRequestAnimWeight, GetRequestAnimWeight

<a id="source-getrequestspeedbias"></a> <a id="source-setrequestanimweight"></a> <a id="source-getrequestanimweight"></a>

Reads back the speed bias for the actions tied to the given request

**Syntax**

```
float GetRequestSpeedBias(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

**Returns:** The speed bias for the indicated request.

**Return Type:** `float`

**Default Return:** `-1`

### SetRequestAnimWeight

Assigns the animation weight for the actions tied to the given request.

**Syntax**

```
void SetRequestAnimWeight(FragmentRequestId requestId, float animWeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |
| animWeight | float | The weight for the animation. |

### GetRequestAnimWeight

Reads back the animation weight for the actions tied to the given request.

**Syntax**

```
float GetRequestAnimWeight(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

**Returns:** The animation weight for the indicated request.

**Return Type:** `float`

**Default Return:** `-1`


Prerequisites: [owning MannequinRequestsBus context](queue-fragment.md).
