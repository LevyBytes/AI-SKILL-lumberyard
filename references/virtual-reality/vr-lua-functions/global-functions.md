# VR Lua Functions

<a id="source-vr-lua-functions-restoring-the-default-layout-for-lumberyard-editor-using-the-viewport-tutorial-getting-started-with-multiplayer-"></a> <a id="source-overview"></a> <a id="source-vr-lua-functions"></a> <a id="source-vr-lua-functions-1"></a> <a id="source-global-functions"></a> <a id="source-hmddevicerequestbus"></a> <a id="source-controllerrequestbus"></a> <a id="source-struct-hmddeviceinfo"></a> <a id="source-struct-trackingstate"></a>

Lua bindings let you drive head-mounted display (HMD) devices that deliver Virtual Reality (VR) experiences from code.

For general information on configuring your Lumberyard game project for VR, see [Create virtual reality projects in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality.md).

### Global Functions

The functions below expose programming interfaces for HMD devices.

****

| Function | Description |
| --- | --- |
| HMDDeviceRequestBusSender HMDDeviceRequestBusSender(EntityId) | Hands back an HMDDeviceRequestBusSender object wired to the given entity. For more information, see [HMDDeviceRequestBus](global-functions.md). |
| ControllerRequestBusSender ControllerRequestbusSender(EntityId) | Hands back a ControllerRequestBusSender object wired to the given entity. For more information, see [ControllerRequestBus](global-functions.md). |

### HMDDeviceRequestBus

Holds functions that report on an HMD and govern its pose and tracking level.

****

| Function | Description |
| --- | --- |
| Bool IsInitialized() | Yields true once an HMD has initialized on the bus; yields false when none is connected or initialization failed. |
| Void RecenterPose() | Treats whichever way the HMD currently points as forward. |
| Void OutputHMDInfo() | Writes the details of the connected HMD (held in the HMDDeviceInfo object) out to the console and log file. |
| Void SetTrackingLevel(int) | Picks the HMD's tracking level. Pass 0 for head-level tracking (player standing); pass 1 for floor-level tracking (player seated or on the floor). |
| HMDDeviceInfo GetDeviceInfo() | Yields an HMDDeviceInfo object describing a connected HMD. For more information, see [struct HMDDeviceInfo](global-functions.md). |
| TrackingState GetTrackingState() | Yields a TrackingState object holding the latest tracking data for a connected HMD. For more information, see [struct TrackingState](global-functions.md). |

### ControllerRequestBus

Reports status details for an HMD controller.

****

| Function | Description |
| --- | --- |
| Bool IsConnected(int controllerIndex) | Yields true when the named controller is connected, false otherwise. Use 0 for the left controller and 1 for the right. |
| TrackingState GetTrackingState(int controllerIndex) | Yields a TrackingState object holding tracking data for a connected controller. Use 0 for the left controller and 1 for the right. For more information, see [struct TrackingState](global-functions.md). |

### struct HMDDeviceInfo

Holds details about a device that show up on screen once that device is detected.

****

| Field | Description |
| --- | --- |
| String productName | The connected HMD's name. Defaults to nullptr. |
| String manufacturer | The name of the firm that built the connected HMD. Defaults to nullptr. |
| Int renderWidth | The HMD's render width in pixels, usually half the device's full resolution since rendering happens per eye. Defaults to 0. |
| Int renderHeight | The render height, in pixels, for one HMD eye. Defaults to 0. |
| Float fovH | The horizontal field of view across both eyes, in radians. Defaults to 0.0f. |
| Float fovV | The vertical field of view, in radians. Defaults to 0.0f. |

### struct TrackingState

Keeps position and connection-state data for the HMD. While an HMD is running, individual parts of it may drop offline or come back online—a controller might disconnect, or the HMD might briefly lose rotational tracking, for example. Consult `TrackingState` to find out which portion of the pose is presently valid.

****

| Field | Description |
| --- | --- |
| PoseState pose | The HMD's position and orientation expressed in object space. For more information, see [struct PoseState](struct-pose-state.md). |
| DynamicsState dynamics | Carries the present physics-dynamics state for the device, including linear velocity, angular velocity, and acceleration. For more information, see [struct DynamicsState](struct-pose-state.md). |
| Int statusFlags | A bit field encoding the current tracking state. For bit flags, see the [enum HMDStatus](struct-pose-state.md). |
