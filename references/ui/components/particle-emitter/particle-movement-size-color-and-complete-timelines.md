# Particle Emitter: Particle movement, size, color and complete timelines



**Particle Movement**

| Name | Description |
| --- | --- |
| Relative to emitter | Move the particles together with the element the Particle Emitter component is attached to. Turn this off and the element drops a trail of particles as the emitter travels across the canvas. |
| Movement co-ordinate type | Pick the coordinate space the particles move in: |
| Speed | Available while Movement co-ordinate type is Cartesian. Type a number setting the starting speed of emitted particles once the emit direction is worked out. |
| Speed variation | Available while Movement co-ordinate type is Cartesian. Type a number setting how much the starting speed of emitted particles varies once the emit direction is worked out. |
| Initial velocity | Available while Movement co-ordinate type is Polar. Type X and Y values for the starting velocity of emitted particles. |
| Initial velocity variation | Available while Movement co-ordinate type is Polar. Type X and Y values for how much the starting velocity of emitted particles varies. |
| Acceleration co-ordinate type | Pick the coordinate space used for particle acceleration: |
| Acceleration | Type X and Y values for each emitted particle's acceleration. |
| Orientation velocity based | Aim the top of each particle along its current velocity vector. |
| Initial orientation velocity based | Aim the top of each particle along its starting velocity vector. |
| Initial rotation | Type how many degrees of initial rotation clockwise from vertical the particle has. |
| Initial rotation variation | Type how many degrees the initial rotation varies by. A value of 10 means a spread of plus or minus 10 degrees around the chosen initial rotation. |
| Rotation speed | Type the rotation speed in degrees clockwise per second. |
| Rotation speed variation | Type how much the rotation speed varies, in degrees clockwise per second. A value of 10 means a spread of plus or minus 10 degrees in the chosen rotation speed. |

**Particle Size**

| Name | Description |
| --- | --- |
| Lock aspect ratio | Pins the emitted particles' width and height to the current aspect ratio. |
| Pivot | Type X and Y values placing the particles' pivot between (0,0) at the top left and (1,1) at the bottom right. |
| Size | Type X and Y values for each emitted particle's size. |
| Size variation | Type X and Y values for how much each emitted particle's size varies. |

**Particle Color**

| Name | Description |
| --- | --- |
| Color | Type RGB values for each emitted particle's color, or click the white square to open the Select Color dialog box. |
| Color brightness variation | Type a decimal from 0 to 1 for how much each emitted particle's brightness varies. |
| Color tint variation | Type a decimal from 0 to 1 for how much each emitted particle's tint varies. |
| Alpha | Type a decimal from 0 to 1 for the alpha applied to emitted particles. |

**Timelines**

| Name | Description |
| --- | --- |
| Speed multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's speed across its lifetime. |
| Width multiplier | Available while **Lock aspect ratio** (under **Particle Size**) is off.  Click the plus sign (**+**) to add keyframes whose curve multiplies the particle's width across its lifetime. |
| Height multiplier | Available while **Lock aspect ratio** (under **Particle Size**) is off.  Click the plus sign (**+**) to add keyframes whose curve multiplies the particle's height across its lifetime. |
| Size multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's size across its lifetime. |
| Color multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's color across its lifetime. |
| Alpha multiplier | Click the plus sign (+) to add keyframes whose curve multiplies the particle's alpha across its lifetime. |
| Time | Type a value from `0` to `1` marking when the keyframe lands in the particle's lifetime.  Here `0` is the start of that lifetime and `1` is the end. |
| Multiplier | Type a value from `-100` through `100` to multiply against whatever this timeline drives.  As an example, with a speed value of `50.0` and a speed multiplier of `2.0` at a keyframe, speed at that keyframe is `100`. |
| In tangent | Governs the in tangent of the current keyframe. Pick one of the following: |
| Out tangent | Governs the out tangent of the current keyframe. Pick one of the following: |
| Ease In | Makes a curve drift gradually into a flat tangent.  Picture, say, a keyframe whose **In tangent** is **Ease In** and **Out tangent** is **Ease Out**: it mirrors how an x3 (x-cubed) curve flattens at its origin tangent. |
| Ease Out | Makes a curve drift gradually away from a flat tangent.  Take a keyframe with **Ease In** on its **In tangent** and **Ease Out** on its **Out tangent**; the shape matches an x3 (x-cubed) curve's flattened tangent right at the origin. |
| Linear | Makes the curve run in a straight line from the keyframe toward the next or previous one. |
| Step | Makes the curve jump straight from the current keyframe value to the next or previous keyframe value. |


Prerequisites: [owning Particle Emitter context](overview.md).
