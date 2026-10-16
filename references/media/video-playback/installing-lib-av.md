# Video Playback: Installing LibAV, Using the Video Playback Component

<a id="source-installing-libav"></a> <a id="source-using-the-video-playback-component"></a>

These steps walk through installing LibAV for Lumberyard.

**To install LibAV**

1. Open the LibAV Windows builds download page.

1. Pick the **release-lgpl** build and pull down the newest x86_64 LibAV. At the time of writing, the most recent build is version 11.7.7.

1. Go to `lumberyard_version/3rdParty` and make a directory called `libav`.

1. Inside the `libav` directory, add a directory named `11.7`.
**Note**
The directory has to be named `11.7` no matter which LibAV version you happen to have.

1. Unpack the `.7z` file into the `11.7` directory.
**Note**
Opening and extracting `.7z` files calls for a 7z tool, for example 7-Zip.

After extraction, the `11.7` directory should contain:
   + A directory named `usr`
   + `config.log`
   + `md5sum`

1. Launch Lumberyard Setup Assistant and confirm on the **Install optional SDKs** page that LibAV is detected.

### Using the Video Playback Component

Once you've worked through the [Prerequisites](prerequisites.md), the **Video Playback** component is ready to use.

The container formats supported by video playback are:
+ `.mp4`
+ `.mkv` (recommended)
+ `.webm` (recommended)

The codecs supported by video playback are:
+ `h.264`
+ `h.265`
+ `VP8` (recommended)
+ `VP9` (recommended)

A basic **Video Playback** component setup involves:
+ Add a **Camera** component
+ Add a **Mesh** and **Video Playback** component
+ Configure your material

**To use the Video Playback component**

1. When your scene has no camera yet, drop a **[Camera](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-camera.md)** component at the spot where the video playback will sit.

The camera is what you'll use to look at your video playback. Make sure it points toward where the video playback component is placed.

1. Create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for more.

1. With the [Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md), attach a **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component to your entity.

1. On the **Mesh** component, pick a **Mesh asset**. The video renders onto this asset. A cube or plane works well as a test mesh.

1. Attach the **Video Playback** component to that same entity.

1. Within the **Video Playback** component, choose the video to display under **Video**.

1. In **Texture name**, type a dollar sign ($) followed by a name for the texture. Any name works, but the leading $ is required to mark it as a render target. As an example, **$videotest** is valid while **videotest** is not.

1. Under **Frame queue ahead count**, set how many frames should be buffered.

A value between `1` and `3` is what we suggest.

Buffering far too many frames (say, **100** frames) can eat memory and degrade performance.

1. Open the [Material Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-intro.md).

1. Click the **Add New Item** icon to make a material. Give it a meaningful name such as **myvideomaterial**.

1. Under **Texture Maps**, on the **Diffuse** line, type the value from your video component's **Texture name** field. The $ character must be included.

1. Shut the **Material Editor** and head back to the [Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md). On the **Mesh** component, set the **Material override** property to the material you just made.

With Lua scripting, you can have the video begin playing as your game starts.
