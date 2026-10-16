# ControllerRequestBus: ControllerRequestBus, GetTrackingState, IsConnected

<a id="source-controllerrequestbus"></a> <a id="source-gettrackingstate-1"></a> <a id="source-isconnected"></a>

Exposes details about the controllers of an HMD device.

### GetTrackingState

Hands back a `TrackingState` object holding tracking details for a connected controller. See [struct TrackingState](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-trackingstate) for more.

**Syntax**

```
TrackingState* GetTrackingState(ControllerIndex controllerIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| controllerIndex | int | Pass 0 for the left controller; 1 for the right one. |

**Returns:** A pointer to the connected controller's `TrackingState` object.

**Return Type:** `TrackingState*`

**Default Return:** `nullptr`

### IsConnected

Reports whether the given controller is connected.

**Syntax**

```
bool IsConnected(ControllerIndex controllerIndex)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| controllerIndex | int | Pass 0 for the left controller; 1 for the right one. |

**Returns:** A Boolean reporting whether the given controller is connected.

**Return Type:** `bool`

**Default Return:** `false`
