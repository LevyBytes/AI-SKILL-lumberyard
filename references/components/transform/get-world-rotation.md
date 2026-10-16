# Transform

<a id="source-getworldrotation"></a> <a id="source-getworldrotationquaternion"></a> <a id="source-setlocalrotation"></a> <a id="source-setlocalrotationquaternion"></a> <a id="source-rotatearoundlocalx"></a> <a id="source-rotatearoundlocaly"></a> <a id="source-rotatearoundlocalz"></a>

Fetches, in radians, the angle about each principle axis by which the world transform is rotated, given in this order: z-axis, y-axis, x-axis.

**Parameters**
None

**Return**
The Euler angles in radians, which indicate the degree of rotation around each principle axis.
Type: Vector3

### GetWorldRotationQuaternion

Fetches the quaternion standing in for the world rotation.

**Parameters**
None

**Return**
The quaternion that represents the world rotation.
Type: Quaternion

### SetLocalRotation

Sets the local rotation about each principle axis, given in this order: z-axis, y-axis, x-axis.

**Parameters**
The Vector3 denoting radian angles of the rotations around each principle axis.
Type: Vector3

**Return**
None

### SetLocalRotationQuaternion

Sets the local rotation matrix from a quaternion.

**Parameters**
The local rotation matrix.
Type: Quaternion

**Return**
None

### RotateAroundLocalX

Turns the entity about the local x-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local x-axis.
Type: Float

**Return**
None

### RotateAroundLocalY

Turns the entity about the local y-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local y-axis.
Type: Float

**Return**
None

### RotateAroundLocalZ

Turns the entity about the local z-axis by a radian angle.

**Parameters**
The radian angle to rotate around the local z-axis.
Type: Float

**Return**
None


Prerequisites: [owning Transform context](component-properties.md).
