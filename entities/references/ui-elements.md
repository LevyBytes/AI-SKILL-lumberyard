# Ui Elements, Using And Creating Ui Prefabs, Setting Canvas Size In Preview, Rulers And Guides ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UI Elements; Using and Creating UI Prefabs; Setting Canvas Size in Preview; Rulers and Guides; Scaling to Device Resolutions; Searching for UI Elements; Slider; Sprite Editor; Configuring UI Anchors and Offsets; Scale to Device.

## UI Elements

### UI Elements

A UI element is an entity you can hang several components on. You might begin with an empty element and bolt on components such as a button, image, slider, or text. Alternatively, you can [add an existing pre-fabricated (prefab) element](ui-editor-prefabs.md)—a scroll box, say, which already has its components attached. Building your own prefab elements is also an option.

The two required components below are added to every UI element on its own:
+ The **Element** component carries the element's **Id** and offers the choice to begin in a disabled state.

By default the **Start enabled** option is on. Clear it to have the element start disabled in the game. A disabled element can't be seen or interacted with by the player, nor can its children, but this has no bearing on how the element looks in the **UI Editor**'s viewport.
+ The **Transform2D** component sets the element's position, spacing, and size relative to its parent (be that parent the canvas or another element). For more, see [Transform2D Component](ui-editor-components-transform.md).

Choosing the **Editor Only** option confines that element and its children to the **UI Editor** alone. So when the launcher, the game, or **Preview** mode in the **UI Editor** renders a UI canvas, elements flagged **Editor Only**—and their children—stay hidden.

**Editor Only** elements come in handy while authoring a UI canvas when you want extra info or visuals that show only during editing. You might, for instance, drop in a UI mockup image of the planned final canvas and flag it **Editor Only** so it appears only while editing. Whoever authors the canvas can then use the image as a placement and configuration guide.

**Note**
Referring to an **Editor Only** element at runtime, from script or code, doesn't work. **Editor Only** elements may reference other **Editor Only** elements. A reference to an **Editor Only** element from one that isn't **Editor Only** triggers an error and possibly undefined behavior.

Each UI element may also carry one [visual component](ui-editor-components-visual.md) (image or text), one [interactive component](ui-editor-components-interactive.md) (button, check box, scroll box, slider, or text input), and one [layout component](ui-editor-components-layout.md) (layout column, layout row, or layout grid). The [remaining components](ui-editor-components-other.md) are the mask and fader, and a UI element can attach either or both.

For every procedure below, manage your UI elements from the **UI Editor**.

**Managing UI Elements in the UI Editor**

| Task | Steps |
| --- | --- |
| To find an element | From the UI Editor menu, choose Edit and then Find Elements, or press Ctrl+F. For more, see [Searching for UI Elements](ui-editor-search-element.md). |
| To create an element | From the UI Editor toolbar, click New and then Empty element. It shows up in the Hierarchy pane and viewport. |
| To move, rotate, or resize an element | Select it, then click the **Move**, **Rotate**, or **Resize** tool on the toolbar. Turn on **Snap to grid** to change elements in steps. |
| To copy an element | Right-click it in the Hierarchy pane or viewport and choose Copy. |
| To nudge an element | To nudge, or shift, an element a pixel at a time, select it and click the Move tool. The arrow keys nudge in the chosen direction. Hold Shift while pressing an arrow key to nudge 10 pixels at a time. |
| To paste a copied element | Right-click anywhere in the Hierarchy pane or viewport and choose Paste. With an element selected, the Paste as sibling and Paste as child options show up. |
| To delete an element | Right-click it in the Hierarchy pane or viewport and choose Delete. |
| To hide an element | Click the eye icon (just right of the element name) in the **Hierarchy** pane or viewport. Click it again to bring the element back. When you hide or show an element, these behaviors apply: |
| To hide all elements | To hide them all, deselect everything and then click the eye icon in the top row of the Hierarchy pane. |
| To prevent selection of an element in the viewport | Click the padlock icon to the right of the element name in the Hierarchy pane. Only that one element becomes unselectable; its children stay selectable. |
| To prevent selection of all elements in the viewport | Deselect everything (click an empty spot in the Hierarchy pane) and then click the padlock icon in the top row of the Hierarchy pane. |
| To rename an element | Double-click it in the Hierarchy pane, type the new name, and press Enter. |
| To nest an element | Select it in the Hierarchy pane and drag it onto the parent element. |
| To change the element draw order | Drag elements up or down in the Hierarchy pane. Drawing runs from the top of the hierarchy list down, so elements lower in the list render in front of those higher up. |

**Topics**
+ [Configuring UI Anchors and Offsets](ui-editor-transform2d.md)
+ [Scaling to Device Resolutions](ui-editor-scaling-device-resolution.md)
+ [Using and Creating UI Prefabs](ui-editor-prefabs.md)
+ [Searching for UI Elements](ui-editor-search-element.md)

## Using and Creating UI Prefabs

### Using and Creating UI Prefabs

| --- |
| A later release will drop this deprecated system entirely. |

Within the **UI Editor**, prefabs are ready-made UI elements and compound elements you can drop onto a canvas. Building your own custom prefabs is also possible.

**To add a prefab element**

1. On the **UI Editor** toolbar, choose **New**, **Element from prefab**.

1. Pick one from:
   + **Button**
   + **Checkbox**
   + **Image**
   + **LayoutColumn**
   + **LayoutGrid**
   + **LayoutRow**
   + **ScrollBox**
   + **ScrollBarHorizontal**
   + **ScrollBarVertical**
   + **Slider**
   + **Text**
   + **TextInput**

That new element shows up in both the **Hierarchy** pane and the viewport.

Once you've built your own element or tweaked an existing prefab, it can be stored as a custom prefab.

**To save a custom prefab element**

1. In the **UI Editor**, right-click an element you authored or changed, either in the **Hierarchy** pane or the viewport.

1. Choose **(Deprecated) Save as Prefab**.

1. Within the **Save As** dialog box, do the following:

1. Browse to wherever you want it saved in the project folder.

1. Give your prefab a `.uiprefab` file extension.

1. Choose **Save**.

From now on your prefab is listed under the **New**, **(Deprecated) Element from prefab** menu.

## Setting Canvas Size in Preview

### Setting Canvas Size in Preview

Adjusting your game UI canvas size inside **UI Editor** **Preview** lets you see how the canvas might render at various screen resolutions and how interactive elements change state. Resizing in **Preview** has no bearing on the canvas size you author at—that's governed by the [**UI Editor**](ui-editor-changing-size.md) itself.

Sizing the canvas in **Preview** comes in handy when you're targeting games that ship to devices with multiple resolutions. Across resolutions you can observe how an element's size and placement shift according to its **Transform2D** properties—anchors, offsets, and the **Scale to Device** settings. The [Transform2D Component](ui-editor-components-transform.md) topic covers those **Transform2D** properties in more detail.

The toolbar's **Canvas scale** reports the scale the canvas is being shown at. Whenever the chosen **Preview canvas size** exceeds the viewport size, the canvas under preview is drawn shrunk down.

## Rulers and Guides

### Rulers and Guides

**Rulers** and **Guides** give you a visual aid for lining up UI elements on the canvas.

**To show or hide Rulers**
+ Pick any one of these:
  + Hit **Ctrl+R**
  + Pick **View** and then **Rulers**

The ruler measures in pixels of canvas space. Magenta marks along the rulers track where your cursor currently sits.

**Guides** appear as green lines you can lean on visually while placing UI elements.

**To show or hide **Guides****
+ Pick any one of these:
  + Hit **Ctrl+;** (semicolon)
  + Pick **View** and then **Guides**

Guides drop at a chosen pixel offset on the canvas. The **UI Editor** draws them as green lines that you can arrange UI elements next to or along.

**To create a guide**

1. Make sure the **Rulers** are showing.

1. Click within the top or side ruler and drag onto the canvas.

Dragging from the top ruler yields a horizontal line; dragging from the side ruler yields a vertical one.

1. Let go where you'd like the guide placed.

1. To reposition a guide, grab it and drag it somewhere else.
**Note**
Repositioning a guide requires you to be in **Move** or **Anchor** mode.

Locking guides protects them from accidental movement. A locked guide also makes it simpler to slide UI elements past and around it.

**To lock guides**
+ Pick **View** and then **Lock Guides**.

**To delete one guide**
+ Grab the guide and drag it off the canvas.

**To delete all guides**
+ Pick **View** and then **Clear Guides**.

The color of every guide can be changed.

**To change guide color**

1. Click an empty spot in the viewport or hierarchy pane so nothing is selected and the **UI Canvas** component shows in the **Properties** pane.

1. Within the **UI Canvas** component, under **Editor settings**, click **Guide color** and choose a new color.

## Scaling to Device Resolutions

### Scaling to Device Resolutions

Pairing the **Scale to Device** property on the **Transform2D** component with the anchoring system lets you author UIs that render across many screen resolutions. The **Scale to Device** property scales an element according to the ratio between the authored canvas size and the target canvas size.

Open the **Preview** canvas in the UI Editor to see what this calculation does.

The [Scale to Device](ui-editor-transform-scale.md) topic has further detail on the **Transform2D** component's **Scale to Device** property.

## Searching for UI Elements

### Searching for UI Elements

Filtering by a UI element's name or by the components attached to it is how you locate elements. The **Find Element** tool lays out the active UI canvas's elements as a hierarchy.

**To open the **Find Element** tool**
+ Within the **UI Editor**, pick any one of these:
  + From the menu, pick **Edit** and then **Find Elements**.
  + Hit **Ctrl+F**.

At first the tree view holds every UI element in the currently active canvas.

**To filter by UI element name**
+ Type the name into the search filter box.

Elements whose names include the typed text stay on screen; the rest disappear.

**To filter by component**

1. Click the filter button beside the search filter box.

1. From the menu that pops up, pick one or more components.

Elements carrying the chosen components remain visible while the others are hidden.
**Note**
For selection, the **Find Element** tool only lists components that the active canvas's UI elements actually use.

Elements failing the search criteria are normally hidden, but a non-matching parent stays on screen when one of its children matches—this preserves the tree structure that displays the elements. Matching elements that are shown render in white text, while non-matching elements kept around purely to hold the tree together render in gray.

Once you've picked one or more UI elements, you can carry that selection over into your **UI Editor** hierarchy.

**To transfer your selections to the **Hierarchy** panel**

1. Within the **Find Elements** tool, pick one or more UI elements. Hold **Ctrl** to grab several at once.

1. Choose **Select in Hiearchy**.

The **Hierarchy** panel comes up with those same UI elements selected.

## Slider

### Slider

Apply the **Slider** component to make an element act like a slider. You typically attach it to an element holding three visual children: one direct child named **Track**, plus two children of that track named **Fill** and **Handle**.

For in-game examples of finished canvases using the **Slider** component, load the level UiFeatures in the project SamplesProject. Hit **Ctrl+G** to start play, then pick **Components**, **Interactable Components**, **Slider**. There you can study assorted slider behaviors and layouts. Hit **Esc** to leave the game.

To inspect those same canvases inside the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Slider` directory. The canvases available are:
+ `Behavior.uicanvas` – Demonstrations of slider behaviors like fill type, handles, and buttons that drive the slider
+ `Rotation.uicanvas` – A demonstration of slider positioning

The slice library offers a prebuilt **Slider** element. Pulling it in automatically generates the slider's track, fill, and handle in your **Hierarchy** pane.

**To add a Slider element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **Slider**.

**To edit a slider component**
Inside the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **Slider** and set the following as needed:
**Interactable**
Consult [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements**, **Track**
Pick an element from the list to supply the slider's background and to bound how far the manipulator travels.
**Elements**, **Fill**
Pick an element from the list to supply the slider's background running from the lower limit up to the center of the manipulator.
**Elements**, **Manipulator**
Pick an element from the list to serve as the slider's movable knob.
**Value**, **Value**
Type the slider's starting value.
**Value**, **Min**
Type the slider's lower limit.
**Value**, **Max**
Type the slider's upper limit.
**Value**, **Stepping**
Type the step amount. For instance, `1` restricts the slider to whole integers.
**Actions**, **Change**
Type a text string. It's emitted as an action on the UI canvas once the slider settles on a new value.
**Actions**, **End Change**
Type a text string. The UI canvas receives it as an action while the slider's value is in flux.

## Sprite Editor

### Sprite Editor

Use the **Sprite Editor** to set up these sprite configurations:
+ Border values for [sliced image types](ui-editor-component-9-sliced.md)
+ [Sprite sheets](ui-editor-component-sprite-sheets.md)

The **Sprite Editor** launches from the **Image** component's properties.

**To open the Sprite Editor**

1. Open the **UI Editor** as described in the preceding section.

1. Choose the ellipsis button beside **Sprite path** and pick the sprite file.

1. Just right of **Sprite path**, click the arrow icon.

The **Sprite Editor** offers these features:
+ **Sprite viewport** – Shows the sprite image.
+ **Border manipulators** – Establishes the border properties used by sliced image types. Drag the dotted lines, known as manipulator positions, to adjust the borders. Moving them updates the matching **Border Properties** values.
+ **Properties**
  + **Image resolution** – The image's size.
  + **Alias** – A brief note describing what the cell represents. This makes sprite-sheet index values easier to read, and you may reuse the same alias string across multiple sprite sheet cells.
  + **Top**, **Bottom**, **Left**, **Right** – How many pixels in from each respective edge the sliced region begins.
+ **Configure Spritesheet** – Shown only for sprites not yet set up as a sprite sheet. See [Configuring Sprite Sheets](ui-editor-component-sprite-sheets.md) for more.

## Configuring UI Anchors and Offsets

### Configuring UI Anchors and Offsets

What sets a UI element's position is its **Transform2D** component. The **Transform2D** component fixes an element's position and size against the edges of its parent. That parent can be another element, when elements are nested, or the canvas itself.

The [Managing UI Anchors and Offsets](ui-editor-anchors.md) topic covers the **Transform2D** component in more detail.

## Scale to Device

### Scale to Device

The **Scale to Device** property assists in building game UIs that render across many screen resolutions. You can preview your canvas at assorted resolutions inside the UI Editor's **Preview Mode**.

To get a device scale, the engine takes the authored-canvas-to-runtime-canvas size ratio and then adjusts it per whichever **Scale to Device** setting you picked. Choosing any **Scale to Device** setting besides **None** multiplies this device scale by the **Transform2D** component's **Scale** property to arrive at the element's final local scale.

These **Scale to Device** settings are on offer:

| Property | Description |
| --- | --- |
| None | Does not scale with the device resolution. |
| Scale to fit (uniformly) | Scales to fit while maintaining the aspect ratio. The final device scale for both X and Y is the minimum of the width and height ratios between the authored canvas size to the viewport size. |
| Scale to fill (uniformly) | Scales to fill while maintaining the aspect ratio. The final device scale for both X and Y is the maximum of the width and height ratios between the authored canvas size to the viewport size. |
| Scale to fit X (uniformly) | Scales to fit horizontally while maintaining the aspect ratio. The final device scale for both X and Y is the ratio between the authored canvas width to the viewport width. |
| Scale to fit Y (uniformly) | Scales to fit vertically while maintaining the aspect ratio. The final device scale for both X and Y is the ratio between the authored canvas height to the viewport height. |
| Stretch to fill (non-uniformly) | Stretches to fill horizontally and vertically without maintaining the aspect ratio. The final device scale is the ratio between the authored canvas size to the viewport size. |
| Stretch to fit X (non-uniformly) | Stretches to fit horizontally, but doesn't stretch vertically. The final device scale for X is the ratio between the authored canvas width to the viewport width. Y doesn't scale with the device resolution. |
| Stretch to fit Y (non-uniformly) | Stretches to fit vertically, but doesn't stretch horizontally. The final device scale for Y is the ratio between the authored canvas height to the viewport height. X doesn't scale with the device resolution. |

Bear these points in mind when using the **Scale to Device** setting:
+ Scaling happens about the element's pivot.
+ Scaling an element leaves the value of its offsets from its anchors untouched.
+ An element's final scale folds in any scale handed down from its parents. Apply **Scale to Device** to a UI element whose children you also want scaling with the device resolution.
+ Setting **Scale to Device** on both a UI element and one of its descendants double-scales that descendant.
+ Steer clear of setting **Scale to Device** on a UI element whose anchors aren't together, since it can misbehave. That happens because, with the anchors already controlling element size against the parent, the **Scale to Device** factor piles on afterward.
**Example**

Set the anchors to these values and the element's size will match the viewport's size:
  + Left = 0%
  + Top = 0%
  + Right = 100%
  + Bottom = 100%

But add a scale on top of those anchor values and the element stops matching the viewport.

### Scale to Device Examples

Each example below illustrates a different **Scale to Device** setting.

Across every example, the background image fills the whole screen with these settings:
+ Anchors (apart): Left = 0%, Top = 0%, Right = 100%, Bottom = 100%
+ Image type: Tiled
+ Scale to Device: None

### Uniform Scaling

In this uniform scaling case, the UI parent element holds a fixed aspect ratio and sits centered and fitted to whatever screen displays it.

The background image is a texture with simple [settings](#ui-editor-transform-scale-uniform).

Every element making up the UI lives inside one parent element, which carries these settings.

**Parent UI element settings**

| Property | Values |
| --- | --- |
| Anchor | Left = 50%, Top = 50%, Right = 50%, Bottom = 50% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Width and Height | Matches the authored canvas size (for example, 1280x720) |
| Scale to device | Scale to fit (uniformly) |

### Scale to Fit Y

In this uniform scale-to-fit-Y case, the layout column and its buttons scale uniformly so they fit vertically on screen whatever the resolution.

The background image is a texture with simple [settings](#ui-editor-transform-scale-uniform).

The elements forming the buttons sit inside a layout column element. That layout column holds the UI buttons and carries these settings.

**Layout Column element settings for uniform scaling to fit Y**

| Property | Values |
| --- | --- |
| Anchors | Left = 50%, Top = 50%, Right = 50%, Bottom = 50% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Scale to device | Scale to fit Y (uniformly) |

### Uniform Scaling While Maintaining Relative Position

In this case, **Scale to Device** resizes both the health bar and the speed indicator to suit the screen resolution. Anchor settings hold their positions, so the health bar always stays in the right corner and the speed indicator always stays centered.

The background image is a texture with simple [settings](#ui-editor-transform-scale-uniform).

The health bar element carries the settings below. Its anchor values pin it to the screen's upper right corner.

**Health bar element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 100%, Top = 0%, Right = 100%, Bottom = 0% |
| Pivot | X = 1.0, Y = 0.0 |
| Scale to device | Scale to fit (uniformly) |

The speed indicator element carries the settings below. Its anchor values keep it at the top center of the screen.

**Health bar element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 50%, Top = 0%, Right = 50%, Bottom = 0% |
| Pivot | X = 0.5, Y = 0.0 |
| Scale to device | Scale to fit (uniformly) |

The images that follow show the health bar and speed indicator scaling with screen resolution while holding their place on screen.

**Note**
The resolutions shown aren't drawn to scale.
