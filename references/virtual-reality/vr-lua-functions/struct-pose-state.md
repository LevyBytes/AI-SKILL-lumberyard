# VR Lua Functions: struct PoseState, struct DynamicsState, enum HMDStatus

<a id="source-struct-posestate"></a> <a id="source-struct-dynamicsstate"></a> <a id="source-enum-hmdstatus"></a>

One particular pose of the HMD device. Every HMD has its own scheme for describing where it sits in three-dimensional space. This structure provides a shared data set bridging a connected device and the rest of the system. Every value lives in a local coordinate space.

****

| Field | Description |
| --- | --- |
| Quaternion orientation | A quaternion giving the HMD's present orientation in object space. |
| Vector3 position | A three-dimensional vector giving the HMD's present position in object space, offset from the centered pose. |

### struct DynamicsState

The dynamics—accelerations and velocities—of the current HMD. Plenty of HMDs can track how VR devices are moving so the system can predict ahead. Velocities and accelerations aren't supported on every device. Every value lives in a local coordinate space.

****

| Field | Description |
| --- | --- |
| Vector3 angularVelocity | A three-dimensional vector giving angular velocity in object space. |
| Vector3 angularAcceleration | A three-dimensional vector giving angular acceleration in object space. |
| Vector3 linearVelocity | A three-dimensional vector giving linear velocity in object space. |
| Vector3 linearAcceleration | A three-dimensional vector giving linear acceleration in object space. |

### enum HMDStatus

The following code shows the status flags for HMDStatus.

```
enum HMDStatus
{
    HMDStatus_OrientationTracked = BIT(1),
    HMDStatus_PositionTracked = BIT(2),
    HMDStatus_CameraPoseTracked = BIT(3),
    HMDStatus_PositionConnected = BIT(4),
    HMDStatus_HmdConnected = BIT(5),
    HMDStatus_IsUsable = HMDStatus_HmdConnected | HMDStatus_OrientationTracked,
    HMDStatus_ControllerValid = HMDStatus_OrientationTracked | HMDStatus_PositionConnected,
};
```


Prerequisites: [owning VR Lua Functions context](global-functions.md).
