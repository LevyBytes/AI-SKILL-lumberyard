# Camera Rig: SlideAlongAxisBasedOnAngle, Transform Behaviors, FaceTarget, FollowTargetFromAngle, FollowTargetFromDistance

<a id="source-slidealongaxisbasedonangle"></a> <a id="source-transform-behaviors"></a> <a id="source-facetarget"></a> <a id="source-followtargetfromangle"></a> <a id="source-followtargetfromdistance"></a>

Reach for **SlideAlongAxisBasedOnAngle** to move the look-at target's position according to an angle. Imagine, say, configuring the target to glide along the forward/backward axis according to pitch. When it pitches downward, the position moves out in front of the target. Where the target rides on the character, looking down lands it ahead of the character while looking up sends it behind.

**SlideAlongAxisBasedOnAngle** has the following properties:

**Axis to slide along**
Pick an axis for the target to slide along:
+ **Forwards and Backwards**
+ **Right and Left**
+ **Up and Down**

**Angle Type**
Pick the angle type the slide keys off:
+ **Pitch**
+ **Yaw**
+ **Roll**

**Vector Component to Ignore**
Pick a vector component to skip: **None**, **X**, **Y**, or **Z**.

**Max Positive Slide Distance**
The farthest slide along the axis once the angle hits 90 degrees.

**Max Negative Slide Distance**
The farthest slide along the axis once the angle hits -90 degrees.

### Transform Behaviors

**Transform Behaviors** are central to how the camera answers the target. You can, for instance, have the camera face the target, trail it from a distance, or trail it at a set angle.

### FaceTarget

**FaceTarget** turns the camera's transform rotation so it looks at the target. Just add it to use it; there's nothing else to configure.

### FollowTargetFromAngle

**FollowTargetFromAngle** has the camera trail the target from an angle you set. It suits top-down, isometric, and side-scrolling cameras well.

**Follow Target from Angle** has the following properties:

**Angle**
Angle at which to follow the target.

**Rotation Type**
Rotation type of the angle for following the target: yaw, pitch, or roll.

**Distance from Target**
The distance in meters from which the camera follows the target.

### FollowTargetFromDistance

**FollowTargetFromDistance** has the camera trail the target from a distance you set. You can also bind named events that make the camera zoom in toward or out from a target.

**FollowTargetFromDistance** has the following properties:

**Follow Distance**
The distance in meters from which the camera follows the target.

**Minimum Follow Distance**
Minimum distance from which the camera follows the target.

**Maximum Follow Distance**
Maximum distance from which the camera follows the target.

**Zoom In Event Name**
Event name that shrinks the current follow distance, effectively zooming in.

**Zoom Out Event Name**
Event name that grows the current follow distance, effectively zooming out.

**Zoom Speed Scale**
Scale amount for the incoming zoom value.

**Player Index**
The index of the player (device index) that this feature supports.


Prerequisites: [owning section or bus context](component-properties.md).
