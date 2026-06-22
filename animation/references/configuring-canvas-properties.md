# Configuring Canvas Properties, Mask, Other Components, Flipbook Animation ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Configuring Canvas Properties; Mask; Other Components; Flipbook Animation; Sprite Sheets; Tooltip Components.

## Configuring Canvas Properties

### Configuring Canvas Properties

With no elements selected, the canvas properties show up in the **UI Editor** **Properties** pane.

![Image not found]

### Rendering Properties

How a canvas renders is governed by these properties:
+ **Draw order** – Sets where this canvas draws in relation to the others. Higher values render above lower ones, and canvases sharing a draw order are drawn by Lumberyard in their load order.
+ **Is pixel aligned** – On by default. Sharpens textures by snapping each element corner's position to the closest whole pixel. So a corner of an element rectangle sitting at 123.45, 678.90 becomes 123.00, 679.00.
+ **Is text pixel aligned** – On by default. Crisps up text by rounding text positions down to the nearest pixel, except where fonts are scaled down, in which case the position rounds to the nearest pixel instead. Leave it unchecked and the text position isn't rounded at all. Turning it off can help when, for instance, a text element is going to animate or move.
+ **Render to texture** – Off by default. Turning it on draws the canvas onto a texture rather than to the screen, and you're asked to supply a **Render target name** for it. Any name works, though by convention you prefix it with a **$** symbol so it's clearly not a texture asset.

### Input Properties

How a canvas deals with input is governed by these properties:
+ **Handle positional** – On by default. Makes the canvas respond automatically to positional input — mouse movement, mouse clicks, touch screen input — and to keyboard input as well whenever an interactive UI element is active (one carrying a **Text Input** component, for example).

You'd typically clear this when the canvas needs no input at all, or when your game routes every input itself and only forwards selected ones to the UI system.
+ **Consume all input** – Off by default. With it on, the canvas swallows *all* input events the whole time it's enabled, whether or not it actually handles a given one. Say canvas A sits over canvas B; you probably don't want canvas B reacting to input while A covers it, so you'd turn this on for canvas A. Modal dialog boxes are another good candidate for this setting.
Keep in mind that whenever a canvas set to consume all input loads, it takes the input away from every other loaded canvas — including ones that themselves consume all input.
+ **Handle multi-touch** – Off by default. Switching it on lets the canvas's elements process multi-touch input, which helps when working with touch-based screens such as mobile devices.
+ **Handle navigation** – Off by default. Switching it on makes the canvas respond automatically to navigation input. On a PC, for instance, the arrow keys shift focus between interactive UI elements and **Enter** activates one. We suggest clearing it for canvases that live in the game world.
+ **Navigation threshold** – How far an analog input — a thumbstick, for instance — must travel before a navigation command fires. Accepts decimals from 0 to 1 and defaults to 0.4. Tune it to match how sensitive your UI's input needs to be.
+ **Navigation repeat delay** – How long, in milliseconds, a held navigation command waits before it starts repeating. Defaults to 300 ms. Tune it to suit your UI.
+ **Navigation repeat period** – How long, in milliseconds, passes after the first repeat delay before a held navigation command fires again. Defaults to 150 ms. Tune it to suit your UI.

For example, with a menu list where holding a button steps to the next item, the navigation settings work like this:

1. Hold the button beyond the *navigation threshold* to step to the next item.

1. Keep holding for a span equal to the *navigation repeat delay* to step a second time.

1. Keep holding for a span equal to the *navigation repeat period* to step a third time. From there, every time another navigation-period span elapses while you hold, it steps again.
+ **First focus element** – Shown when **Handle navigation** is on. **First focus element** sets which element takes focus the moment a canvas loads with no mouse present. For more about element navigation, see [First Focus Element](ui-editor-components-firstfocus.md).

### Tooltips Properties

How a canvas shows tooltips is governed by this property:
+ **Tooltip display element** – Picks which element the game shows when a user pauses over an interactive element. Choose one from the drop-down list, which holds the elements on your current canvas that carry the **TooltipDisplay** component. For more about the **Tooltips** components, see [Tooltip Components](ui-editor-components-tooltips.md).

### Editor Settings Properties

UI Editor behavior is governed by these properties:
+ **Snap distance** – How far apart grid positions sit when **Snap to grid** is turned on in the toolbar.
+ **Snap rotation** – How many degrees each rotation step covers when you spin an element in the viewport with the rotation gizmo and **Snap to grid** is on in the toolbar.
+ **Guide color** – The color used for this canvas's guide lines. For more on using guides in **UI Editor**, see [Rulers and Guides](ui-editor-rulers-guides.md).
+ **Texture atlases** – The texture atlas this canvas loads. A texture atlas can cut the number of draw calls in some cases, giving your UI better performance. For more on *texture atlases*, see [Using Texture Atlases](ui-editor-texture-atlases.md).

## Mask

### Mask

Attaching a **Mask** component to an element lets you expose only the portions of its child elements (an image or some text, say) that fall inside the mask visual. Put differently, wherever the mask visual is opaque, it carves out a window-like shape, and the descendant elements show through only at that shape.

**To try finished, in-game canvases that use a **Mask** component**

1. [Open the Samples Project](configurator-projects.md#project-configurator-launch-projects).

1. Once Lumberyard Editor is up, open the `UI` directory and load the **UiFeatures** level.

1. Press **Ctrl+G** to play the game.

1. Choose **Components**, **Other Components**, **Mask**.

1. Press **Esc** to exit the game.

**To open those same canvases within the **UI Editor****
+ Browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Mask` directory.

These are the canvases available to open:
+ `AlphaMask.uicanvas` – Demonstrates masking with a texture that carries an alpha channel.
+ `Basic.uicanvas` – A straightforward mask sample.
+ `ChildMaskElement.uicanvas` – Shows how a child element can draw the mask.
+ `ImageMode.uicanvas` – Covers the various image modes you can apply to the mask image.
+ `MaskingInteractables.uicanvas` – Illustrates the way masks behave alongside components.
+ `NestedMasks.uicanvas` – Demonstrates masks placed inside other masks.
+ `TextMask.uicanvas` – Uses text as the mask's visual component.

By default, adding a **Mask** component makes the element's own visual component the mask, which is typically an **Image** component. For a mask that isn't rectangular, point that **Image** component at a texture carrying an [alpha channel](ly-glos-chap.md#alpha_channel) so transparent and opaque regions are defined. The mask visual then governs which parts of the child elements come through: only whatever overlaps the mask visual remains visible. Said another way, the opaque areas reveal the children while the transparent areas conceal them. A **Text** component or a **Particle Emitter** component can serve as the mask visual as well.

To animate a mask, make it movable. If you'd rather not drag all of its children along, supply a dedicated child element as a second mask visual on top of the visual already on the mask element. That child mask element may itself hold as many children as your mask visual requires.

A frequent pairing is a mask together with a [ScrollBox prefab element](ui-editor-components-scrollbox.md).

**To add simple mask with an Image component as the visual**

1. From the [**UI Editor**](ui-editor-using.md) toolbar, choose **New**, **Empty Element**; treat this as your parent element.

1. Over in the **Properties** pane, choose **Add Component**, **Image** to give it an **Image** component.

1. Choose **Add Component**, **Mask**.

1. To create a child element, right-click the parent and choose **New**, **Empty Element**.

1. With the child element selected, give it an **Image** component too.

1. Within the **Properties** pane, click the folder icon beside **Image**, **Sprite Path** and pick an image for the child element.

1. Open any image file from your current project directory.

1. Back on the parent element, in the **Properties** pane, use the folder icon next to **Image**, **Sprite Path** to choose the texture or image that will serve as the mask.

1. Open an image file in your current project directory. The mask image needs opaque regions (revealing the content of child elements) and transparent regions (hiding the content of child elements).

1. In the **Properties** pane, under **Mask**, select **Use alpha test**.

**To edit a Mask component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **Mask** and set the parameters below as needed:

## Other Components

### Other Components

An element can carry the fader component, the mask component, or both at once.

**Topics**
+ [Fader](#ui-editor-components-fader)
+ [Mask](ui-editor-components-mask.md)
+ [Flipbook Animation](ui-editor-components-other-flipbook.md)

### Fader

A **Fader** component lets you alter the transparency of an element and everything beneath it in one move.

**To try finished, in-game canvases that use a **Fader** component**

1. [Open the Samples Project](configurator-projects.md#project-configurator-launch-projects).

1. After Lumberyard Editor starts, choose **File**, **Open** and load the UiFeatures level.

1. Press **Ctrl+G** to play the game.

1. Choose **Components**, **Other Components**, **Fader**. Both a direct fade and an animated fade are available to look at.

1. Press **Esc** to exit the game.

**To open those same canvases within the **UI Editor****
+ Browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Fader` directory.

These are the canvases you can open:
+ `AnimFade.uicanvas`
+ `DirectFade.uicanvas`

**To edit a fader component**

1. From the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **Fader**.

1. For the **Fade** multiplier, drag the slider to a value somewhere between `0` (invisible) and `1` (opaque), then press **Enter**.

## Flipbook Animation

### Flipbook Animation

With the **FlipbookAnimation** component you can build basic image-driven animations by cycling through the frames, or cells, of a [sprite sheet](ui-editor-component-sprite-sheets.md).

**To try finished, in-game canvases that use a FlipbookAnimation component**

1. [Open the Samples Project](configurator-projects.md#project-configurator-launch-projects).

1. Once Lumberyard Editor has started, choose **File**, **Open** and load the UiFeatures level.

1. Press **Ctrl+G** to play the game.

1. Next choose **Components**, **Other Components**, **Flipbook Animation**.

1. Pick **None**, **Linear**, or **PingPong**, then click **Start**.

1. Use **Stop** to halt the animation. Press **Esc** to exit.

**To view this canvas in the **UI Editor****

1. Browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Flipbook` directory.

1. Open `Flipbook.uicanvas`.

The **FlipbookAnimation** component goes on elements that already carry an [**Image**](ui-editor-components-image.md) component. That **Image** component also has to reference a sprite file that's been set up as a [sprite sheet](ui-editor-component-sprite-sheets.md).

**To add and configure a FlipbookAnimation component**

1. First create a [sprite sheet](ui-editor-component-sprite-sheets.md) for your animation image, if you haven't yet.

1. Add an [**Image**](ui-editor-components-image.md) component.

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

## Sprite Sheets

### Sprite Sheets

An image can be set up to act as a sprite sheet.

A sprite sheet packs several distinct images—icons, buttons, and other UI assets, for instance—into one combined image. Keeping every image in its own file works too, but a sprite sheet brings a few benefits:
+ Faster performance – Lumberyard reads a single image off disk for the whole set of assets rather than fetching many of them individually. Pulling lots of separate images means lots of hard-drive seeks, which is costly.
+ Workflow improvements – With a multi-frame animation, say, juggling one image that holds every frame beats wrangling a pile of separate files. That streamlines editing and similar tasks.

Asset management gets simpler in other ways too. You might, for example, keep all your buttons in a single `mainmenu_ui_assets_spritesheet.png` instead of a string of files like `mainmenu_button1.png`, `mainmenu_button2.png`, and so on.

**Example**
The image below holds 12 walking images laid out in one row.

In the procedure that follows, you split that image into 12 columns while setting up the sprite sheet. After that you can pick which slice of the image your **Image** component shows.

**To configure an image as a sprite sheet**

1. Within the [Sprite Editor](ui-editor-sprite-editor.md), click **Configure Spritesheet** at the bottom-left corner.

The **Configure Spritesheet** view adds two new panels, **Configure Spritesheet** and **Select cell**.

1. Type in how many rows and columns you want. For the walking images example that's 12 columns and 1 row. These figures slice the sprite into an even grid, assuming every cell of the sprite sheet shares the same (uniform) dimensions.

1. Over in the **Select cell** panel, click a cell to choose it and bring up its properties.

1. For slice scaling on individual cells, drag the dotted guides to wherever you want them. The **Top**, **Bottom**, **Left**, and **Right** values refresh on their own to match the new positions.

For more about slice scaling, see [Sliced Image Type](ui-editor-component-9-sliced.md).

1. Click **Save** to keep your edits and close the **Sprite Editor**, or click **Cancel** to discard them and close it.

1. To pin down which sprite sheet cell you want to use, set the right **Index** number in the **Image** component properties.

The **Sprite Editor** numbers the indices across the sprite sheet rows and columns, left to right and then top to bottom, beginning at 0 (zero).

Any **Alias** you set in the **Sprite Editor** properties shows up alongside the index numbers as well.

Whatever cell you picked then shows up in the **UI Editor** viewport.

## Tooltip Components

### Tooltip Components

An element can take a **Tooltip** component, a **TooltipDisplay** component, or both. They let a tooltip pop up while the pointer hovers over an interactive element.

For in-game examples of finished canvases that use **Tooltip** components, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Other Components**, **Tooltips**. The examples cover tooltip text choices and display styles. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Tooltips` directory.

The canvases you can open are:
+ `TextOptions.uicanvas`
+ `Tooltips.uicanvas`

### Tooltip

A **Tooltip** component holds the tooltip's text. Put a tooltip component on any interactive element that should show a tooltip in the pause state.

**To edit a tooltip component**

1. Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **Tooltip**.

1. Type a text string.

### TooltipDisplay

The **TooltipDisplay** component sets out how the tooltip displays. Put a **TooltipDisplay** component on whichever element will visually stand in for the tooltip. You also have to point the canvas's [**Tooltip display element**](ui-editor-canvas-properties.md#editor-properties-tooltips) property at this element. For more, see [Configuring Canvas Properties](ui-editor-canvas-properties.md).

**To edit a TooltipDisplay component**
+ Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **TooltipDisplay** and use the following settings as needed:
**Trigger Mode (v1.24 and later)**
Pick what triggers the tooltip:
  + **On Hover** – The tooltip shows up while the pointer is over the interactive element and vanishes once the pointer leaves it.
  + **On Press** – The tooltip shows up while the interactive element is pressed and held, and vanishes when the press lets go. Keep in mind the pointer may already be somewhere else on the canvas by the time the release happens.
  + **On Click** – The tooltip shows up on a pointer click—a press plus a release—on the interactive element. It vanishes on the next pointer click anywhere on the canvas. Note that clicking the same entity hides the tooltip, which then comes back after the **Delay time** you set.
On mobile devices, **On Press** or **On Click** is often preferable to **On Hover**.
Whatever the trigger, the tooltip's appearance is held back by the **Delay time** value. And in every case the tooltip disappears after a fixed span set by Lumberyard, no matter what the trigger conditions otherwise call for.
**Auto position**
Places the element automatically according to the positioning mode. That mode comes from the **Positioning** property.
**Positioning**
Pick a positioning mode:
  + **Offset from mouse** – Place the element so its pivot sits a set distance from the pointer. That distance comes from the **Offset** property.
  + **Offset from element** – Place the element so its pivot sits a set distance from the pivot of whatever element triggered the tooltip display.
**Offset**
The offset applied when the element is positioned automatically.
**Auto size**
Resizes the element on its own to fit the tooltip string. The text element is a child of the element, and its text comes from the **Text** property. With **Auto size** on, keep the text element's anchors spread apart so the text element can expand and contract with its parent.
**Text**
The child element that displays a tooltip string.
**Delay time**
How long to wait before the element appears.
**Display time**
How long the element stays on screen.
**Show sequence**
The animation sequence played as the element is about to appear.
**Hide sequence**
The animation sequence played as the element is about to disappear.
