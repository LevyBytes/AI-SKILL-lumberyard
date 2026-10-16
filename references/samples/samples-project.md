# Samples Project: Samples Project, Audio Sample

<a id="source-samples-project"></a> <a id="source-samples-project-1"></a> <a id="source-audio-sample"></a>

****

| --- |
| The tools and features referenced in this topic are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through either the [Project Configurator] or the [command line]. For a fuller picture of legacy features, consult the [Lumberyard Legacy Reference]. |

What the Samples Project bundles is a pair of collections — sample levels and code — that show off how to put various Lumberyard features to use.

You'll find the Samples Project's level files in the `lumberyard_version\dev\SamplesProject\Levels` directory.

Within the `Samples` subdirectory are these levels:
+ [Advanced Rin Locomotion](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-rin-locomotion-sample.md)
+ [Audio Sample](samples-project.md)
+ [Fur Technical Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur.md)
+ [Metastream Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-metastream.md)
+ [Script Canvas Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-basic-sample.md)
+ [Scripted Entity Tweener Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener.md)
+ [Simple Jack Locomotion](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-jack-locomotion-sample.md)

Within the `UI` subdirectory are these levels:
+ UI Features – Shows off [UI components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components.md), [UI animation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation.md), [font rendering](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-fonts.md), [language support and localization](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/localization-intro.md), and C++ canvases plus custom components.
+ [UI in 3D World](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-placing-canvases-3d.md) – Shows off placing game UI onto 3D objects.
+ [UI Main Menu Lua Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-loading-canvases-lua.md) – Shows off loading a UI canvas by way of Lua.
+ UI Main Menu Script Canvas Sample – Shows off loading a UI canvas with the [**Script Canvas** editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-intro.md).

### Audio Sample

What this sample shows is how to pair the [**Audio Trigger**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-trigger.md) and [**Audio Rtpc**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-rtpc.md) components with Lua scripts so that a door opening and closing makes the matching sounds.

The level file's Lua script is fully annotated to explain the example. These sounds are tied together:
+ Sounds
  + Door open
  + Door creak
  + Door creak stop
  + Door slam
+ Rtpc
  + Creak volume
  + Creak pitch

To run the example, do this:
+ Press **W/S** to swing the door.
+ Press **Q** to open the door.
+ Press **E** to open the door.
+ Press the **spacebar** to open or close the door.

To bring up the Lua script, pick the **Door** entity (which sits under **DoorTest**), then click the **{ }** button beside the script property to launch the Lua IDE.

For more about audio, configuring sounds, and working with Wwise LTX, see [Adding Audio and Sound Effects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-intro.md).
