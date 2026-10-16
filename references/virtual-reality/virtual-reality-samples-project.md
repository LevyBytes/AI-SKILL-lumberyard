# Virtual Reality Samples Project: Virtual Reality Samples Project

<a id="source-virtual-reality-samples-project"></a> <a id="source-virtual-reality-samples-project-1"></a>

A template for building virtual reality (VR) applications on any supported device — that's the Virtual Reality Samples Project. It comes set up with the baseline gems (HMD Framework, Oculus, and OpenVR) that VR requires, and it showcases the following core VR features:
+ Room-scale VR setup
+ Tracked controller input system
+ Spatialized audio playback
+ Stereo 360 video playback

Illustration: Example image from the VR project sample level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-virtual-reality.md)).

**To install the Virtual Reality Samples Project**

1. Grab the `vrproject.zip` package from [Lumberyard Downloads] and unpack it into your Lumberyard directory, such as `lumberyard_version\`

1. Launch [Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md), and on the **Summary** page click **Configure project**.
**Note**
For the VR project to start up properly, you have to open the Project Configurator by way of Lumberyard Setup Assistant. That route lets Lumberyard Setup Assistant move the SDKs it needs out of the `3rdParty` directory and into the `dev\VirtualRealityProject` directory.

1. In the Project Configurator, pick **VirtualRealityProject**, then click **Set as default**.

1. Close the Project Configurator.

1. Bring up Lumberyard Setup Assistant.

1. Download the SDKs needed to view video playback for the Virtual Reality Samples Project.
**Important**
Video playback on the TV in the `VR_TVR`oom_Sample** level has to be switched on before you can watch any video. For how to set up video playback, see [Setting Up Video Playback](../media/video-playback/prerequisites.md).

1. Close Lumberyard Setup Assistant.

1. With video playback setup finished, you also have to [build](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md) the virtual reality project.

1. Start `Editor.exe` from one of these directories:
   + For Visual Studio 2017, use the `lumberyard_version\dev\Bin64vc141` directory.
   + For Visual Studio 2019, use the `lumberyard_version\dev\Bin64vc142` directory.

**Topics**
+ [VR Islands Level](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-islands.md)
+ [VR TV Room Level](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-vr-tv-room.md)
+ [VR Xylophone Level](samples/vr-xylophone-level.md)
+ [VR Box Garden Level](samples/vr-box-garden-level.md)
