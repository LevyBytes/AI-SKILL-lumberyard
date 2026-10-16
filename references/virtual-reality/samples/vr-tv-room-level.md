# VR TV Room Level: VR TV Room Level, Using Components in the VR TV Room Level, Cycling Through Video Playback Options

<a id="source-vr-tv-room-level"></a> <a id="source-vr-tv-room-level-1"></a> <a id="source-using-components-in-the-vr-tv-room-level"></a> <a id="source-cycling-through-video-playback-options"></a>

As a demonstration, the VR TV Room level is a simple VR level configured to play 2D video, 3D video, and 360 video on a VR device. Inside it you'll find these pieces:
+ 2D video
+ 3D video
+ `Input Configurator` entity – Kicks off an input event when the trigger button is pressed.
+ `VideoPlayback_Toggle` entity – Holds a **[Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-script-canvas.md)** component that waits for the input event and then flips visibility.
+ `Screen_Toggle_Sphere` entity – Holds a Lua script that makes the 3D video sphere trail the VR camera.

To learn how to install the project that ships the VR TV Room level, refer to [Virtual Reality Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-virtual-reality.md).

### Using Components in the VR TV Room Level

With the **[Video Playback](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-videoplayback.md)** component, you can map a diffuse texture onto whichever video you choose. From there, the material built on that diffuse texture can be applied to any mesh.

Illustration: Video Playback and Script Canvas components for the VR TV Room level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-tv-room.md)).

The **Script Canvas** component and its graph let you put playback into loop mode and have it begin the moment the level starts.

Illustration: Example Script Canvas graph for the VR TV Room level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-tv-room.md)).

### Cycling Through Video Playback Options

Here the TV Room level walks you through rotating between video playback options. Pulling the trigger button during play steps the television through 2D video, 3D video, 360 video, and an off state. Lumberyard pulls this off with four entities — one per playback option — and you toggle each entity's visibility to mirror what plays on the level's television.

A single static mesh produced both the 2D and the 3D videos, differing only in material. The 360 video came about by fixing a sphere to a camera and giving it a 3D video material.
