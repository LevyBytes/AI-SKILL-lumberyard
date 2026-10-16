# Flipbook Animation: Flipbook Animation

<a id="source-flipbook-animation"></a> <a id="source-flipbook-animation-1"></a>

With the **FlipbookAnimation** component you can build basic image-driven animations by cycling through the frames, or cells, of a [sprite sheet](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-sprite-sheets.md).

**To try finished, in-game canvases that use a FlipbookAnimation component**

1. [Open the Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md#project-configurator-launch-projects).

1. Once Lumberyard Editor has started, choose **File**, **Open** and load the UiFeatures level.

1. Press **Ctrl+G** to play the game.

1. Next choose **Components**, **Other Components**, **Flipbook Animation**.

1. Pick **None**, **Linear**, or **PingPong**, then click **Start**.

1. Use **Stop** to halt the animation. Press **Esc** to exit.

**To view this canvas in the **UI Editor****

1. Browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Flipbook` directory.

1. Open `Flipbook.uicanvas`.

The **FlipbookAnimation** component goes on elements that already carry an [**Image**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-image.md) component. That **Image** component also has to reference a sprite file that's been set up as a [sprite sheet](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-sprite-sheets.md).

**To add and configure a FlipbookAnimation component**

1. First create a [sprite sheet](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-component-sprite-sheets.md) for your animation image, if you haven't yet.

1. Add an [**Image**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-image.md) component.

For the **SpriteType**, choose **Sprite/Texture asset**.

For the **Sprite path**, click **Browse** (…), go to the folder holding the sprite sheet asset you built, and select that sprite sheet.

1. Add a **FlipbookAnimation** component.

1. Set up the **FlipbookAnimation** properties:
**Start Frame**
The sprite sheet cell index that serves as the animation's opening frame. Keep this at or below the **End Frame** value.
**End Frame**
The sprite sheet cell index that serves as the animation's final frame. Keep this at or above the **Start Frame** value.
**Loop start frame**
The sprite sheet cell index marking the first frame of the looped section of the animation. This must be at least the **Start Frame** value and below the **End Frame** value. It does nothing when **Loop Type** is **None**.
Match it to the **Start Frame** value to loop the whole animation. To play an intro before the loop kicks in, give it a value above the **Start Frame**.
**Loop Type**
Offers these choices:
   + **None** –No looping at all. Playback runs from the **Start Frame** to the **End Frame** and then halts.
   + **Linear** – Once playback hits **End Frame**, it jumps back to the **Start Frame** and runs to **End Frame** again, repeating until the player stops it by hand.
   + **PingPong** – Flips the playback direction. On reaching either the **End Frame** or the **Start Frame**, the animation reverses, bouncing between the two frames until the player ends it.
**Frame delay**
How many seconds to wait before the following frame is shown.
**Auto Play**
When turned on, the flipbook animation begins playing as soon as the canvas loads.
