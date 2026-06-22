# Capturing Image Frames, Comment Node, Web Communicator Cloud Gem Authentication And Aws Policies, Cloth Component ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Capturing Image Frames; Comment Node; Web Communicator Cloud Gem Authentication and AWS Policies; Cloth component; Fog Volume.

## Capturing Image Frames

### Capturing Image Frames

Image frames can be captured by way of render output, a capture track, or console variables.

**Topics**
+ [Capturing Image Frames with Render Output](#cinematics-image-capture-render-output)
+ [Capturing Image Frames using a Capture Track](#cinematics-image-capture-track)
+ [Capturing Image Frames with Console Variables](#cinematics-image-capture-cvar)

### Capturing Image Frames with Render Output

Image frames can be grabbed through the Track View's **Render Output** tool.

**To capture image frames using Render Output**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, click **Tools**, **Render Output**.

1. In **Render Output**, fill in the input and out properties, then click **Add**. The capture then shows up under **Batch**.

1. Click **Start** to begin the capture.

**Note**
The aspect ratio for captured image frames may need adjusting.

**To change the aspect ratio for image frame captures**

1. From Lumberyard Editor, open **Edit**, **Editor Settings**, **Global Preferences**.

1. Within **Preferences**, click **Viewports**.

1. Beneath **General Viewport Settings**, alter the value of **Perspective View Aspect Ratio**. Its default value is `1.3333`.

### Capturing Image Frames using a Capture Track

Image frames can be captured as a sequence runs in game mode.

**To capture image frames using a capture track**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, right-click the **Director** node and choose **Add Track**, **Capture**.

1. Double-click the new track to drop in a capture keyframe. The following key properties are available to set:
****
[[See the AWS documentation website for more details]]

1. Build a Script Canvas graph that plays the sequence the moment the game starts.

### Capturing Image Frames with Console Variables

Capture image frames using the console variables below. For more information, see [Using the Console Window](console-intro.md).

**Capture Image Frames Console Variables**

| Console Variable | Description |
| --- | --- |
| fixed_time_step | Drops the game speed so the sequence holds a steady frame rate throughout. A time step of `0.04`, for instance, pins gameplay to 25 fps. Default value: `0.0` |
| capture_frames | Switches frame capture on when its value is `1`. |
| capture_file_format | Picks the output format for the images. Valid values: `.jpg`, `.tga`, `.tif` |
| capture_file_prefix | Picks a file name prefix for captured frames. Default: `Frame` |
| capture_buffer | Picks which buffer type to capture. Valid values:  `0` = Color (RGB pixels) `1` = Color with Alpha (RGBA pixels where the alpha channel is set to 255 where geometry exists) |

## Comment Node

### Comment Node

The **Comment** node lets you attach comments to your track view sequence. It serves mostly production needs and never renders in the game.

**To add a Comment node in the Track View**

1. Within the Track View, right-click either the sequence (top node) or the **Director** node in the tree as appropriate, then click **Add Comment Node**.

1. For each key listed below, click the matching key found beneath the **Comment** node.

1. To place a key, double-click the spot you want on its highlighted timeline row. Double-click the green marker, then beneath **Key Properties** type a value into **Value**.

**Comment Node Key Properties**

| Property | Description |
| --- | --- |
| Unit Pos X | position of the text horizontally |
| Unit Pos Y | position of the text vertically |
| Text | [[See the AWS documentation website for more details]] |

## Web Communicator Cloud Gem Authentication and AWS Policies

### Web Communicator Cloud Gem Authentication and AWS Policies

Out of the box, the Web Communicator authentication system relies on authenticated Amazon Cognito users together with AWS Signature Version 4. For more information, see [Authenticating Requests (AWS Signature Version 4)] in the *AWS General Reference*.

**Note**
Lumberyard recommends against opening up unauthenticated access. Surrender the say over which clients reach your [AWS IoT] network and you may end up footing surprise charges.

Web Communicator produces two policies for you, both needed to reach AWS IoT:
+ A `PlayerAccess` role permitted to connect, subscribe, and pull messages from whatever AWS resource has been wired into Web Communicator.
+ An AWS IoT policy under which authenticated users present their Amazon Cognito Identity as the connecting client ID. The aggregate channel is then granted exactly the permissions requested by the other cloud gems.

These generated policies work as-is; you needn't alter them. Should you want to tweak them, the sections that follow give reference samples of what gets generated.

### Amazon Cognito Policy Sample

The sample Amazon Cognito policy below grants the `IotPlayerPermissions1` user the rights to connect, subscribe, and receive.

```
{
    "Action": [
        "iot:Connect",
        "iot:Subscribe",
        "iot:Receive"
    ],
    "Resource": [
        "*"
    ],
    "Effect": "Allow",
    "Sid": "IotPlayerPermissions1"
}
```

### AWS IoT Policy Sample

The sample AWS IoT policy below is the kind attached to a client. The policy that ends up applied is an aggregation of the channels drawn from whichever cloud gems the client relies on.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iot:Connect"
      ],
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:client/${
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Receive"
      ],
      "Resource": [
        "*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iot:Subscribe"
      ],
      "Resource": [
        "arn:aws:iot:us-east-1:123456789012:topicfilter/Gems/CloudGemWebCommunicator/Broadcast",

"arn:aws:iot:us-east-1:123456789012:topicfilter/Gems/CloudGemWebCommunicator/Private/${
      ]
    }
  ]
}
```

## Cloth component

### Cloth component

This feature ships as a preview release and may still change.

The **Cloth** component reads the vertices of whatever mesh it points at as cloth particles, then drives them with physical properties, forces, and constraints so the result behaves like fabric. Attach it to any entity that already carries a **Mesh** or **Actor** component. A single entity can hold several cloth components at once.

The **NVIDIA Cloth gem** is what supplies the **Cloth** component.

To learn how to work with the **Cloth** component, refer to Simulate cloth with NVIDIA Cloth.

**Contents**
+ Base properties
+ Motion constraints properties
+ Backstop properties
+ Damping properties
+ Inertia properties
+ Wind properties
+ Collision properties
+ Self Collision properties
+ Fabric stiffness properties
+ Fabric compression properties
+ Fabric stretch properties
+ Tether constraints properties
+ Quality properties

### Base properties

**Simulate in editor**
Turn on to run the cloth simulation directly inside the editor.

**Mesh node**
Picks which mesh node gets simulated as cloth. Only meshes that carry **Cloth** modifiers assigned through **FBX Settings** show up in this list.

**Mass**
A scale multiplier laid over the mass of every cloth particle. Setting this property to **0.0** freezes all the cloth particles in place.

**Custom Gravity**
Turn on to ignore the global gravity setting and dial in a gravity value just for this cloth.

**Gravity**
Defines the gravity acting on this cloth. Its default of **-9.81** along the **Z** axis matches standard gravity.
The **Custom Gravity** property is what unlocks the **Gravity** property.

**Gravity Scale**
A scale multiplier laid over the gravity acting on cloth particles.

**Stiffness frequency**
A stiffness exponent that tunes how stiff the overall cloth simulation feels. The engine applies this exponent per second to the following properties:
+ **Damping**
+ **Damping - Linear drag**
+ **Damping - Angular drag**
+ **Wind - Air drag coefficient**
+ **Wind - Air lift coefficient**
+ **Self collision - Stiffness**
+ **Fabric stiffness**
+ **Fabric compression**
+ **Fabric stretch**
+ **Tether - Stretch**

### Motion constraints properties

**Max distance**
The farthest a cloth particle is allowed to travel, measured in meters.

**Scale**
A scale value applied across all motion constraints.
**0.0**: the constraints do nothing.
**1.0**: the constraints take full effect.

**Bias**
A bias in meters folded into every motion constraint. Anything from **-Infinity** to **Infinity** is valid.

**Stiffness**
How stiff the motion constraints behave.
**0.0**: no stiffness reaches the constraints.
**1.0**: full stiffness reaches the constraints.

### Backstop properties

**Note**
You only see Backstop properties when the **Cloth** modifier for the chosen **Mesh node** declares a **Backstop** vertex color stream in **FBX Settings**.

**Radius**
How large, in meters, the backstop sphere is.

**Back offset**
The meter offset for backstop spheres sitting behind the cloth.

**Front offset**
The meter offset for backstop spheres sitting in front of the cloth.

### Damping properties

**Damping**
Damping applied to cloth particle velocity.
**0.0**: leaves velocity untouched.
**1.0**: drops velocity to zero.

**Linear Drag**
The share of velocity passed on to cloth particles.
**0.0**: the particles feel nothing.
**1.0**: the global particle velocity is damped.

**Angular Drag**
The share of angular velocity passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: the global particle angular velocity is damped.

### Inertia properties

**Linear**
The share of linear acceleration passed on to cloth particles.
**0.0**: the particles feel nothing.
**1.0**: linear acceleration is physically accurate.

**Angular**
The share of angular acceleration passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: angular acceleration is physically accurate.

**Centrifugal**
The share of angular velocity passed on to turning cloth particles.
**0.0**: the particles feel nothing.
**1.0**: angular velocity is physically accurate.

### Wind properties

**Note**
Wind from these component properties touches only the cloth tied to this component. If you need wind that reaches multiple components spread across several entities, see Create global or localized wind forces with PhysX.

**Note**
When both the **Air drag** and **Air lift** coefficients below sit at **0.0**, wind is switched off entirely.

**Enable local wind velocity**
Turn on to give this cloth its own **Local velocity** for wind. Leave it off and the velocity coming from Physics::WindBus is used instead.

**Local velocity**
A wind vector (direction plus magnitude) expressed in world coordinates. The bigger the magnitude, the stronger the wind force.
The **Enable local wind velocity** property is what enables the wind **Local velocity** property.

**Air drag coefficient**
Sets how strongly air drag pulls on the cloth particles.

**Air lift coefficient**
Sets how strongly air lift acts on the cloth particles.

**Air density**
The air density that feeds the drag and lift math.

### Collision properties

**Friction**
Governs how much friction arises between cloth particles and colliders.
**0.0**: turns **Friction** off.

**Mass scale**
Governs how fast a cloth particle's mass ramps up while it collides.
**0.0**: turns **Mass scale** off.

**Continuous detection**
With continuous collision detection, the engine works out the time of impact between cloth particles and colliders for cleaner collisions.
That quality boost can cost performance, so reserve **Continuous detection** for cases that genuinely need it.

**Affects static cloth particles**
Turn on so colliders are allowed to push static cloth particles around. A static cloth particle is one whose inverse mass is **0.0**.

### Self Collision properties

**Distance**
In meters, the smallest gap that colliding cloth particles have to keep between one another.
**0.0**: **Self collision** disabled.

**Stiffness**
How stiff the self collision constraints are.
**0.0**: **Self collision** disabled.

### Fabric stiffness properties

**Horizontal**
The stiffness value used for horizontal stretch and compression constraints.
**0.0**: none of those horizontal constraints exist.

**Horizontal multiplier**
A scale value used for horizontal stretch and compression constraints.
**0.0**: none of those horizontal constraints are applied.
**1.0**: those horizontal constraints apply in full.

**Vertical**
The stiffness value used for vertical stretch and compression constraints.
**0.0**: none of those vertical constraints exist.

**Vertical multiplier**
A scale value used for vertical stretch and compression constraints.
**0.0**: none of those horizontal constraints are applied.
**1.0**: those horizontal constraints apply in full.

**Bending**
The stiffness value used for bending constraints. It controls how readily a cloth folds over onto itself.
**0.0**: No bending constraints.

**Bending multiplier**
A scale value used for bending constraints.
**0.0**: none of the bending constraints are applied.
**1.0**: the bending constraints apply in full.

**Shearing**
The stiffness value used for shearing constraints. It controls how readily a cloth twists.
**0.0**: no shearing constraints exist.

**Shearing multiplier**
A scale value used for shearing constraints.
**0.0**: none of the shearing constraints are applied.
**1.0**: the shearing constraints apply in full.

### Fabric compression properties

**Horizontal limit**
The compression limit for horizontal constraints. **Horizontal multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Horizontal compression disabled.

**Vertical limit**
The compression limit for vertical constraints. **Vertical multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Vertical compression disabled.

**Bending limit**
The compression limit for bending constraints. **Bending multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Bending compression disabled.

**Shearing limit**
The compression limit for shearing constraints. **Shearing multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Shearing compression disabled.

### Fabric stretch properties

**Note**
For the **Fabric stretch** properties, let the cloth stretch by lowering the **Stiffness** of **Tether constraints** or by raising its **Scale**.

**Horizontal limit**
The stretch limit for horizontal constraints. **Horizontal multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Horizontal stretch disabled.

**Vertical limit**
The stretch limit for vertical constraints. **Vertical multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Vertical stretch disabled.

**Bending limit**
The stretch limit for bending constraints. **Bending multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Bending stretch disabled.

**Shearing limit**
The stretch limit for shearing constraints. **Shearing multiplier** in the **Fabric stiffness** property group feeds into this property.
**0.0**: Shearing stretch disabled.

### Tether constraints properties

**Stiffness**
How stiff the tether constraints are.
**0.0**: the tether constraints switch off.
**1.0**: the tether constraints act like springs.

**Scale**
A scale factor for tether constraint **Stiffness**

### Quality properties

**Solver frequency**
The solver iterations the engine targets each second. How many iterations actually run per second depends on a range of performance factors, yet at minimum one iteration runs every frame no matter what value you choose.

**Acceleration filter iterations**
The count of iterations used to average the delta time factor that drives gravity and external acceleration.

**Remove static triangles**
Turn on to strip out triangles built entirely from static cloth particles. This helps performance, but those discarded static particles then drop out of collision and self collision calculations.

## Fog Volume

### Fog Volume

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Building fog effects into your game is what the **Fog Volume** component is for. For details, see [Volumetric Fog](rendering-graphics-fog-volumetric.md).

Out of the box, the **Fog Volume** component draws in nonvolumetric mode. Turning on volumetric rendering requires you to set the `e_VolumetricFog` console variable. For details, see [Console Variables for Volumetric Fog](rendering-graphics-fog-volumetric-console-variables.md) and [Using the Console Window](console-intro.md).

**Note**
A **[Box Shape](component-shapes.md)** component has to be attached to the same entity as the **Fog Volume** component. That **Box Shape** component is what the entity relies on to define where the fog sits.

Global fog properties can also be adjusted from the **Time of Day** editor. For details, see [Setting Global (Time of Day) Fog](weather-fog-global.md).

![Fog Volume component example.]

**Contents**
+ [Fog Volume Properties](#component-fog-volume-properties)
  + [Rendering General](#component-fog-volume-rendering-general)
  + [Fall Off Settings](#component-fog-volume-fall-off-settings)
  + [Ramp (Volumetric Fog Only)](#component-fog-volume-ramp)
  + [Density Noise (Volumetric Fog Only)](#component-fog-volume-density-noise)
  + [Light Component Fog Properties](#fog-component-light-property)
+ [Volumetric Fog Examples](#component-fog-examples)

### Fog Volume Properties

These are the properties on the **Fog Volume** component:

**Volume type**
Pick the shape of the volume, either an ellipsoid or a cuboid. For either shape, the boundaries come from a **[Box Shape](component-shapes.md)** component attached to the entity.

**Color**
Color of the fog. Pick a color from the **Color Picker**.
Default: `255`, `255`, `255`

**HDR Dynamic (Nonvolumetric fog only)**
Sets how bright the fog color appears.
Default: `0`
Valid values: `0` – `20`

**Use global fog color**
When `true`, the **Color** property is disregarded and the global fog color takes over instead. Within the **Time of Day** editor, the global fog color comes from the **Color (bottom)** parameter. For details, see [Setting Global (Time of Day) Fog](weather-fog-global.md).
Default: `False`

**Soft edges**
Sets a factor that softens the fog volume's edges. As you look at the fog volume, the fog tapers off gradually into what surrounds it.
Default: `1`
Valid values: `0` to `1`

**Wind influence (Volumetric fog only)**
Sets how much the global wind pushes on the fog volume.
Default: `1`
Valid values: `0` to `20`

**Fog Density**
Sets how dense the fog volume is.
Default: `1`
Valid values: `0` to `1000`

**Density offset**
Sets the offset for the fog volume's density. Larger values thin out the fog near the edges.
Default: `0`
Valid values: `-1000` to `1000`

**Near cutoff**
Halts rendering of the fog volume based on how far the camera sits from the object, measured in meters.
Default: `0`
Valid values: `0` to `2`

### Rendering General

These are the rendering options on the **Fog Volume** component:

** Minimum spec**
The lowest specifications required for the fog volume to switch on.
Default: Low

**View distance multiplier**
Tunes the farthest view distance.
Default: `1`
Valid values: `0` to ∞ (infinity)

**Ignore vis. areas**
Sets whether the **Fog Volume** component reaches visible areas and clip volumes. When `true`, the fog volume leaves visible areas and clip volumes alone.
Default: `False`

**Affect this area only**
Sets whether the **Fog Volume** component touches only the given area. When `false`, the **Fog Volume** component is free to reach several visible areas and clip volumes.
Default: `False`

### Fall Off Settings

These are the fall off settings on the **Fog Volume** component:

**Longitude**
The direction of the fall off, or where the fog begins fading in world space. Set this to `0` so the fog begins fading along the east side of the **Fog Volume** component.
Default: `0`
Valid values: `0` to `360`

** Latitude**
The direction of the fall off, or where the fog begins fading in world space. Set this to `90` so the fog begins fading at the top of the **Fog Volume** component.
For details, see [Volumetric Fog Examples](#component-fog-examples).
Default: `90`
Valid values: `0` to `360`

**Shift**
Sets how far the fog density slides along the fall-off direction. A positive value pushes thicker fog layers toward the fall off direction of the fog volume, while a negative value pushes thicker layers the opposite way.
Default: `0`
Valid values: `-50` — `50`

**Scale**
Scales how the density spreads along the fall-off direction. Larger values make the fog fall off faster.
Default: `1`
Valid values: `-50` to `50`

### Ramp (Volumetric Fog Only)

These are the ramp options on the **Fog Volume** component:

**Start**
Sets where the fog density ramp begins, in meters.
Default: `1`
Valid values: `0` to `30000`

**End**
Sets where the fog density ramp ends, in meters.
Default: `50`
Valid values: `0` to `30000`

**Influence**
Sets how much the fog density ramp matters.
Default: `0`
Valid values: `0` to `1`

### Density Noise (Volumetric Fog Only)

These are the density noise options on the **Fog Volume** component:

**Scale**
Sets the noise value for the fog volume density. This parameter governs how thick the individual fog patches are. A low value thins the fog density and widens the gaps between fog patches.
Default: `1`
Valid values: `0` to `10`

**Offset**
Shifts the noise value applied to the density. Set a value to break the solid fog volume shape apart into patches.
Default: `1`
Valid values: `-2` to `2`

**Time frequency**
Sets how often, in time, the density noise varies. High frequencies produce fog that shifts rapidly. Use this parameter to have individual fog patches reshape themselves over their lifetime.
As a best practice, keep this value low. High values make the fog reshape too rapidly.
Default: `0`
Valid values: `0` to `1`

**Spatial frequency**
Sets the spatial frequency of the density noise. Use this parameter to control how much patchy fog appears in the fog volume. Raising the z-value builds a layered look in the volume by stacking fog patches on one another. Larger x- and y-values yield more separate fog patches inside the volume.
Default: `10`, `10`, `10`

### Light Component Fog Properties

When you attach light components to your entities, you also gain the following parameters for those light components:

**Volumetric Fog**
Lets the light influence volumetric fog.

**Volumetric Fog Only**
Lets the light influence volumetric fog while leaving other objects, meshes among them, untouched.

**Example**
The example below has the **Volumetric Fog On** parameter turned on for the light component.

![Fog Volume component and light component where Volumetric Fog is enabled.]

**Example**
The example below has the **Volumetric Fog** parameter turned off for the light component.

![Fog Volume component and light component where Volumetric Fog is disabled.]

For more on light components, see [Rendering](component-components.md#component-entity-rendering).

### Volumetric Fog Examples

**Example**
The example below sets **Latitude** to `0`. The fall off shows up on the fog volume's left side, running along the x-axis.

![Fog Volume component example with fall off on one side, or 0 degrees latitude.]

**Example**
The example below sets **Latitude** to `90`. The fall off shows up on top of the fog volume.

![Fog Volume component example fall off on the top of the volume, or 90 degrees latitude.]

**Note**
On the **Fog Volume** component, the **Latitude** and **Longitude** parameters operate in world space. Changes to the local transform leave these parameters unaffected. Together the **Latitude** and **Longitude** parameters position the fog volume on the xy-plane. By supplying different values you can aim the fog volume in any direction.
