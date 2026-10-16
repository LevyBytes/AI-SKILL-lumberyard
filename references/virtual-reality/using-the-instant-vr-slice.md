# Using the InstantVR Slice: Using the InstantVR Slice

<a id="source-using-the-instantvr-slice"></a> <a id="source-using-the-instantvr-slice-1"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

The **instantVR** slice bundles entities, scripts, and assets that hand you the basic building blocks of VR functionality, giving you a launch point for building your own VR application.

The VR functionality this slice supplies covers:
+ An implementation of models-tracked controllers
+ Teleportation that uses a navigation mesh to mark out a valid area
+ Generation of an initial navigation area

The **instantVR** slice ships as part of the Virtual Reality Project sample level. Before running the procedure below, follow [VirtualRealityProject](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-virtual-reality.md) to download, install, and select the Virtual Reality Project.

**To use the **instantVR** slice**

1. In the [**Asset Browser**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md), browse to `dev\VirtualRealityProject\slices\`.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-instant-vr.md)

1. Drag `instantvr.slice` into the viewport.

The Lumberyard beaver marks the starting location in this slice, and two controllers plus a navigation area also turn up.

1. Click the **VR Preview** button to switch on VR preview, then press **Ctrl+G** to run your level.

The trigger buttons on your controllers let you teleport around the space.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-instant-vr.md)

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-instant-vr.md)
