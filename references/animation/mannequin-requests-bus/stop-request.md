# MannequinRequestsBus: StopRequest, GetRequestStatus, ForceFinishRequest, SetRequestSpeedBias

<a id="source-stoprequest"></a> <a id="source-getrequeststatus"></a> <a id="source-forcefinishrequest"></a> <a id="source-setrequestspeedbias"></a>

Halts the actions tied to the given request.

**Syntax**

```
void StopRequest(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | Specifies the ID of the request for which actions should be stopped. |

### GetRequestStatus

Reads back the status of the given request

**Syntax**

```
IAction::EStatus GetRequestStatus(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request to retrieve status for. |

**Returns:** The status of the request.

**Return Type:** `IAction::EStatus`

**Default Return:** `IAction::EStatus::None`

### ForceFinishRequest

Compels the actions tied to the given request to wrap up.

**Syntax**

```
void ForceFinishRequest(FragmentRequestId requestId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The ID of the request. |

### SetRequestSpeedBias

Assigns the speed bias for the actions tied to the given request.

**Syntax**

```
void SetRequestSpeedBias(FragmentRequestId requestId, float speedBias)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requestId | FragmentRequestId | The request ID. |
| speedBias | float | The speed bias for this animation |


Prerequisites: [owning MannequinRequestsBus context](queue-fragment.md).
