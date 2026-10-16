# CameraRequestBus: SetFov, SetNearClipDistance, SetFarClipDistance, SetFrustumWidth, SetFrustumHeight

<a id="source-setfov"></a> <a id="source-setnearclipdistance"></a> <a id="source-setfarclipdistance"></a> <a id="source-setfrustumwidth"></a> <a id="source-setfrustumheight"></a>

Sets the camera's field of view, expressed in degrees.

**Syntax**

```
void SetFov(float fov)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| fov | float | The field of view in degrees. Valid values satisfy 0 < fov < 180. |

### SetNearClipDistance

Places the near clip plane at the given distance, in meters, away from the camera.

**Syntax**

```
void SetNearClipDistance(float nearClipDistance)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| nearClipDistance | float | The distance, in meters, away from the camera. Keep it small, yet above 0. |

### SetFarClipDistance

Places the far clip plane at the given distance, in meters, away from the camera.

**Syntax**

```
void SetFarClipDistance(float farClipDistance)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| farClipDistance | float | The distance, in meters, away from the camera. |

### SetFrustumWidth

Sets the width of the camera frustum.

**Syntax**

```
void SetFrustumWidth(float width)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | The camera frustum's width. |

### SetFrustumHeight

Sets the height of the camera frustum.

**Syntax**

```
void SetFrustumHeight(float height)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| height | float | The camera frustum's height. |


Prerequisites: [owning CameraRequestBus context](get-fov.md).
