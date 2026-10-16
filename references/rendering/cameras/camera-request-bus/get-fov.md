# CameraRequestBus: CameraRequestBus, GetFov, GetNearClipDistance, GetFarClipDistance, GetFrustumWidth, GetFrustumHeight

<a id="source-camerarequestbus"></a> <a id="source-getfov"></a> <a id="source-getnearclipdistance"></a> <a id="source-getfarclipdistance"></a> <a id="source-getfrustumwidth"></a> <a id="source-getfrustumheight"></a>

Exposes camera properties and services for use.

### GetFov

Fetches the camera's field of view, expressed in degrees

**Syntax**

```
float GetFOV()
```

**Returns:** The camera's field of view, given as a float.

**Return Type:** `float`

**Default Return:** `s_defaultFoV`

### GetNearClipDistance

Fetches, in meters, how far the camera sits from the near clip plane.

**Syntax**

```
float GetNearClipDistance()
```

**Returns:** How far the camera sits from the near clip plane, given as a float in meters.

**Return Type:** `float`

**Default Return:** s_`defaultNearPlaneDistance`

### GetFarClipDistance

Fetches, in meters, how far the camera sits from the far clip plane.

**Syntax**

```
float GetFarClipDistance()
```

**Returns:** How far the camera sits from the far clip plane, given as a float in meters.

**Return Type:** `float`

**Default Return:** s_`defaultFarClipPlaneDistance`

### GetFrustumWidth

Fetches the width of the camera frustum.

**Syntax**

```
float GetFrustumWidth()
```

**Returns:** The camera frustum's width, given as a float.

**Return Type:** `float`

**Default Return:** s_`defaultFrustumDimension`

### GetFrustumHeight

Fetches the height of the camera frustum.

**Syntax**

```
float GetFrustumHeight()
```

**Returns:** The camera frustum's height, given as a float.

**Return Type:** `float`

**Default Return:** s_`defaultFrustumDimension`
