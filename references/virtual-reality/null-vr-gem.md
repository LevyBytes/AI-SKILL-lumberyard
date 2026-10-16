# NullVR Gem: NullVR Gem, Console Variables

<a id="source-nullvr-gem"></a> <a id="source-nullvr-gem-1"></a> <a id="source-console-variables"></a>

The NullVR gem lets you push your level through the head-mounted display (HMD) framework even with no VR device plugged in — which makes it handy for debugging VR graphics.

It ranks below the other VR gems and their devices in priority. So if some other VR gem is on and its matching VR device is connected, the HMD framework goes with that gem instead. NullVR kicks in only when no other VR gem is enabled and no VR device is attached.

While Lumberyard is running on NullVR, the console shows:

```
[HMD][Null] - Null Device
```

### Console Variables

Turning the NullVR Gem on makes a handful of console variables available. They only do anything while NullVR is actually in use — that is, no other VR gem is on and no other VR device is connected.

**Note**
The defaults listed below were taken from Vive as of this writing.

`hmd_null_aspectRatio`
Aspect ratio of the null VR implementation.
Default: 0.9

`hmd_null_eyeOffsetX`
Eye X offset (horizontal distance).
Default: -0.0346999988

`hmd_null_fov`
The field of view in radians. Can be updated at runtime.
Default: 1.91986

`hmd_null_fovH`
The field of view height in radians. Used on start.
Default: 1.84633982

`hmd_null_fovV`
The field of view width in radians. Used on start.
Default: 1.94590104

`hmd_null_frustumPlane_horizontalDistance`
Frustum plane horizontal distance.
Default: -0.0701720715

`hmd_null_frustumPlane_verticalDistance`
Frustum plane vertical distance.
Default: -0.00206005573

`hmd_null_renderHeight`
The height of the render texture in pixels. Set once on start.
Default: 1680

`hmd_null_renderWidth`
The width of the render texture in pixels. Set once on start.
Default: 1512
