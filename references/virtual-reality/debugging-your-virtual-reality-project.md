# Debugging your Virtual Reality Project: Debugging your Virtual Reality Project

<a id="source-debugging-your-virtual-reality-project"></a> <a id="source-debugging-your-virtual-reality-project-1"></a>

Debugging your virtual reality project can happen either from a running game instance or from within Lumberyard Editor. The head-mounted displays Lumberyard supports emit debugging information once debugging is switched on.

**To enable debugging**
+ Switch on one or both of the following [console variable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-cvars.md)s:
  + Set **hmd_debug_info** to **1** (enabled) – Shows debug information supplied by the associated HMD SDK.
  + Set **hmd_debug_camera** to **1** (enabled) – Tries out an editor-style debug camera at runtime. With it on, players steer the camera with the WASD keys relative to where the camera faces, the HMD included. In ordinary (non-VR) mode, hold the right mouse button to swing the camera's rotation.

While in debug mode, motion controllers show up as white crosshairs. So if you've assigned an object or entity to stand in for the motion controller in the gameplay world, it renders with white crosshairs. The picture below shows two controllers—one with render geometry assigned, the other without.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-debug.md)
