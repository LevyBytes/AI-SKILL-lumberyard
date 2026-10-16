# Video Playback Bink

<a id="source-video-playback-bink"></a> <a id="source-video-playback-bink-1"></a> <a id="source-prerequisites"></a> <a id="source-using-the-video-playback-bink-component"></a> <a id="source-lua-bindings-for-video-playback-bink"></a> <a id="source-global-functions"></a>

The **Video Playback Bink** component lets an entity show a video inside your Lumberyard level. As one use, a flat or plane entity can stand in for a movie screen. Attach the component to the entity and point it at the Bink video file you want shown.

A video can also run on a level loading screen. See [Defining Game and Level Load Screens](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-load-screens.md) for the details.

Through Script Canvas or Lua scripting, you can drive playback, pausing, or stopping in response to what the player does.

### Prerequisites

Using the **Video Playback Bink** component requires the following:
+ Acquire a Bink license. Reach out to [RAD Game Tools] about how to license Bink.
+ Install the **Video Playback Bink** gem along with the Bink libraries into the gem.
**Note**
Access to this gem depends on having a Bink license. The gem ships with installation instructions.
+ Turn on the **Video Playback Bink** gem for your game project. See [Enabling Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md).
+ Rebuild your game project.

**Topics**
+ [Prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-videoplayback-bink.md#prerequisites-videoplayback-bink-component)
+ [Using the Video Playback Bink Component](prerequisites.md)
+ [Lua Bindings for Video Playback Bink](prerequisites.md)

### Using the Video Playback Bink Component

Once you've worked through the [Prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-videoplayback-bink.md#prerequisites-videoplayback-bink-component), the **Video Playback Bink** component is ready to use.

The `.bk2` format and the Bink codec are what video playback supports here.

A basic **Video Playback Bink** component setup involves:
+ Add a **Camera** component
+ Add a **Mesh** and **Video Playback Bink** component
+ Configure your material

**To use the Video Playback Bink component**

1. When your scene has no camera yet, drop a **[Camera](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-camera.md)** component at the spot where the video playback will sit.

The camera is what you'll use to look at your video playback. Make sure it points toward where the video playback component is placed.

1. Create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for more.

1. With the [Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md), attach a **[Mesh](../../rendering/mesh.md)** component to your entity.

1. On the **Mesh** component, pick a **Mesh asset**. The video renders onto this asset. A cube or plane works well as a test mesh.

1. Attach the **Video Playback Bink** component to that same entity.

1. Within the **Video Playback Bink** component, choose the video to display under **Video**.

1. In **Texture name**, type a dollar sign ($) followed by a name for the texture. Any name works, but the leading $ is required to mark it as a render target. As an example, **$videotest** is valid while **videotest** is not.

1. Under **Frame queue ahead count**, set how many frames should be buffered.

A value between `1` and `3` is what we suggest.

Buffering far too many frames (say, **100** frames) can eat memory and degrade performance.

1. Open the [Material Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-intro.md).

1. Click the**Add New Item** icon to make a material. Give it a meaningful name such as **myvideomaterial**.

1. Under **Texture Maps**, on the **Diffuse** line, type the value from your video component's **Texture name** field. The $ character must be included.

1. Shut the **Material Editor** and head back to the [Entity Inspector](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md). On the **Mesh** component, set the **Material override** property to the material you just made.

With Lua scripting, you can have the video begin playing as your game starts.

### Lua Bindings for Video Playback Bink

Lua bindings let you talk to video playback components you've dropped into your scene through code. Lua gives you a means to build elaborate logic around playing, pausing, and stopping videos.

### Global Functions

These functions expose programming interfaces into the video playback systems.
