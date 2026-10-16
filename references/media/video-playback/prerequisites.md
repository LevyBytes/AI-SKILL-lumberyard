# Video Playback: Video Playback, Prerequisites, Setting Up Video Playback, Installing FFmpeg

<a id="source-video-playback"></a> <a id="source-video-playback-1"></a> <a id="source-prerequisites"></a> <a id="source-setting-up-video-playback"></a> <a id="source-installing-ffmpeg"></a>

The **Video Playback** component lets an entity show a video inside your Lumberyard level. As one use, a flat or plane entity can stand in for a movie screen. Attach the component to the entity and point it at the video file you want shown.

A video can also run on a level loading screen. See [Defining Game and Level Load Screens](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-load-screens.md) for the details.

Through Script Canvas or Lua scripting, you can drive playback, pausing, or stopping in response to what the player does.

### Prerequisites

Using the **Video Playback** component requires the following:
+ Install either FFmpeg or LibAV.
+ Turn on the **Video Playback** gem for your game project. See [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).
+ Rebuild your game project.

**Important**
The current Lumberyard release needs two extra steps before FFmpeg works.
Inside the file `\dev\Gems\VideoPlayback\Code\Source\decoder.h`, add this preprocessor directive at line 32.

```
   #pragma warning(disable : 4996)
```
That directive turns off the FFmpeg-related compilation warnings that would otherwise be promoted to errors.
After the project finishes compiling, copy the `.dll` files yourself from `\3rdParty\FFmpeg\3.2\bin\` over to the build output folder `\dev\Bin64vc141_or_vc142`

The video can additionally be configured for visual stereo (this is not audio stereo). Verifying this feature requires a virtual reality head mounted display (HMD).

**Note**
The **Video Playback** component has no audio support at present, though you can fire off audio playback on its own if you want sound alongside the video.

**Topics**
+ [Prerequisites](prerequisites.md)
+ [Setting Up Video Playback](prerequisites.md)
+ [Using the Video Playback Component](installing-lib-av.md)
+ [Setting Up Stereo Video Playback](setting-up-stereo-video-playback.md)
+ [Lua Bindings for Video Playback](setting-up-stereo-video-playback.md)

### Setting Up Video Playback

Getting video playback working in Lumberyard starts with installing either FFmpeg or LibAV.
+ When both are present, FFmpeg is the one Lumberyard chooses.
+ To go with LibAV instead, take out FFmpeg and refer to [Installing LibAV](installing-lib-av.md).

**Note**
A license may be needed for some third-party software. Read the terms of service before you install it.

### Installing FFmpeg

These steps walk through installing FFmpeg for Lumberyard.

**To install FFmpeg**

1. From the [FFmpeg] download page, find a Windows build.

1. Grab a developer build (occasionally called a "shared" build) that ships with `bin`, `include`, and `lib` directories. Unzip the files.

1. Go to `lumberyard_version/3rdParty` and make a directory called `FFmpeg`.

1. Within **FFmpeg**, add a directory named `3.2`.
**Note**
The directory has to be called `3.2` no matter which FFmpeg version you happen to have.

1. Place the `bin`, `include`, and `lib` folders into the `lumberyard_version/3rdParty/FFmpeg/3.2` directory.

1. Launch Lumberyard Setup Assistant and confirm on the **Install optional SDKs** page that FFmpeg is detected.
