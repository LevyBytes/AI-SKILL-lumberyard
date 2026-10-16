# Transform: GetLocalRotation, GetLocalRotationQuaternion, SetLocalScale, SetLocalScaleX, SetLocalScaleY, SetLocalScaleZ, GetLocalScale

<a id="source-getlocalrotation"></a> <a id="source-getlocalrotationquaternion"></a> <a id="source-setlocalscale"></a> <a id="source-setlocalscalex"></a> <a id="source-setlocalscaley"></a> <a id="source-setlocalscalez"></a> <a id="source-getlocalscale"></a>

Fetches, in radians, the angle about each principle axis by which the local transform is rotated, given in this order: z-axis, y-axis, x-axis.

**Parameters**
None

**Return**
Indicates how much in radian is rotated around each principle axis.
Type: Vector3

### GetLocalRotationQuaternion

Fetches the quaternion standing in for the local rotation.

**Parameters**
None

**Return**
The quaternion that represents the local rotation.
Type: Quaternion

### SetLocalScale

Sets the transform's local scale.

**Parameters**
Local scale of the transform, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetLocalScaleX

Sets the transform's local scale on the x-axis.

**Parameters**
X-axis coordinate for the local scale.
Type: Float

**Return**
None

### SetLocalScaleY

Sets the transform's local scale on the y-axis.

**Parameters**
Y-axis coordinate for the local scale.
Type: Float

**Return**
None

### SetLocalScaleZ

Sets the transform's local scale on the z-axis.

**Parameters**
Z-axis coordinate for the local scale.
Type: Float

**Return**
None

### GetLocalScale

Fetches the scale value along each axis in local space.

**Parameters**
None

**Return**
Scale value for each axis in local space.
Type: Vector3


Prerequisites: [owning Transform context](component-properties.md).
