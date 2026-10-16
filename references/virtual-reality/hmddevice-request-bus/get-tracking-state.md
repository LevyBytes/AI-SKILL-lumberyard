# HMDDeviceRequestBus: HMDDeviceRequestBus, GetTrackingState, RecenterPose, SetTrackingLevel, OutputHMDInfo, GetDeviceInfo

<a id="source-hmddevicerequestbus"></a> <a id="source-gettrackingstate"></a> <a id="source-recenterpose"></a> <a id="source-settrackinglevel"></a> <a id="source-outputhmdinfo"></a> <a id="source-getdeviceinfo"></a>

The HMD device bus that talks to the rest of the engine. Each device the engine supports resides in its own Gem and backs this bus. A device folds the underlying SDK into one object so the rest of the system can use it easily. Every device that gets created should register itself with the EBus, by way of the EBus function `BusConnect`(), so that it is recognized as a usable device during initialization.

### GetTrackingState

Fetches the HMD's latest tracking state.

**Syntax**

```
TrackingState* GetTrackingState()
```

**Returns:** The tracking state.

**Return Type:** `TrackingState*`

**Default Return:** `nullptr`

### RecenterPose

Re-centers the HMD's current pose around wherever the viewer is presently looking.

**Syntax**

```
void RecenterPose()
```

### SetTrackingLevel

Chooses the HMD's current tracking level. The supported levels are listed in struct `TrackingLevel`.

**Syntax**

```
void SetTrackingLevel(const AZ::VR::HMDTrackingLevel level)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| level | AZ::VR::HMDTrackingLevel | Which tracking level to apply to the current HMD. Valid values: `kHead` - the sensor behaves as though the player is standing. `kFloor` - the sensor behaves as though the player is seated or on the floor. |

### OutputHMDInfo

Writes the details of the HMD that is presently connected (held in the [struct HMDDeviceInfo](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-hmddeviceinfo) object) out to the console and the log file.

**Syntax**

```
void OutputHMDInfo()
```

### GetDeviceInfo

Fetches the device info object belonging to this specific HMD.

**Syntax**

```
HMDDeviceInfo* GetDeviceInfo()
```

**Returns:** A pointer to the current HMD's [struct HMDDeviceInfo](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-ref-vr.md#lua-scripting-ref-vr-struct-hmddeviceinfo).

**Return Type:** `HMDDeviceInfo*`

**Default Return:** `nullptr`
