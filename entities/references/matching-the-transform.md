# Matching The Transform, Lumberyard Ui 2 0 Developer Documentation, Managing Ui Anchors And Offsets, Asset Drag And Drop ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Matching the Transform; Lumberyard UI 2\.0 Developer Documentation; Managing UI Anchors and Offsets; Asset Drag and Drop; Checkbox; Sliced Image Type; UI Components; Actions; Auto Activate; Button; Draggable.

## Matching the Transform

### Matching the Transform

Rather than hand-copying values from one entity's position over to another, the ditto feature shares an entity's transform data from a source entity to a target. With it, you can replicate the same transform data across your entities. For instance, when you want child entities all facing one direction, select them and apply the change in a single pass through the ditto feature.

**To match a transform using the ditto feature**

1. In the viewport, select an entity.

1. Hold **Ctrl** and click the middle mouse button on a target entity. As soon as the target is picked, the current selection's transform takes on the target's.
**Example**

The example below uses the ditto feature to copy one entity's orientation onto another, leaving both entities with matching values.
![[Share the transform data from one entity to another using the ditto feature in Lumberyard.]]

A shortcut for the ditto feature follows.
****
[[See the AWS documentation website for more details]]

### Ditto a Group Selection

The ditto feature also works on a whole group of entities, which simplifies editing several entities together.

**To match the transform for a group of entities**

1. In the viewport, select a group of entities.

1. Hold **Ctrl** and click the middle mouse button to align an entity's transform data with the group manipulator.
**Example**

In the example that follows, you pick a group of entities (a group selection of tires) and use the ditto feature to match a target entity (the car).
![[Share the transform data from multiple entities to another using the ditto feature in Lumberyard]]

A shortcut for the ditto feature follows.
****
[[See the AWS documentation website for more details]]

### Ditto a Group Selection to Local Space

Dittoing a group of entities to local space lets you edit those entities in local space relative to another entity.

**To ditto a group selection to local space**

1. In the viewport, select a group of entities.

1. Hold **Ctrl** and **Alt** and click the middle mouse button to pick a target entity. Doing so sets every entity in the selected group to the local space of the target you chose.
**Example**

In the following example, pick a group of entities and use the ditto feature to align them to the target entity's local space.
![[Use the ditto feature to set the local space for a selection of entities to a target entity in Lumberyard.]]

A shortcut for using the ditto feature on a group selection follows.
****
[[See the AWS documentation website for more details]]

## Lumberyard UI 2\.0 Developer Documentation

### Lumberyard UI 2.0 Developer Documentation

Lumberyard's editors and tools are driven by UI 2.0, the user interface framework that shipped with Amazon Lumberyard version 1.25. Built on the C++ Qt UI library, it can be extended so you can add your own customizations and modifications.

### What is Lumberyard UI 2.0?

The purpose behind UI 2.0 is to make workflows easy to use and to help your game designers and developers turn ideas into fast simulations. As we built the new LumberyardUI, four tenets guided us:
+ Efficiency
+ Accessibility
+ Familiarity
+ Modularity

We delivered on that by giving you a full kit of Qt-based interface building blocks, letting you assemble tools that suit your own purposes while preserving one consistent, standardized UI experience right across the Lumberyard Editor.

As you build tools, you can reach for the same controls now in use throughout Lumberyard, which include these elements:
+ Breadcrumbs
+ Browse edit *(input field with button)*
+ Button
+ Card
+ Check box / toggle switch
+ Color picker and color label
+ Combo box
+ Filtered search widget
+ Gradient slider
+ Hyperlinks
+ Line edit
+ Menu
+ Progress indicators
+ Radio buttons
+ Reflected property editor
+ Scrollbar
+ Segment control
+ Slider
+ Sliders with combo box
+ Spin-box *(Line edit with drag support)*
+ Vector input spin-box
+ Splitter
+ Styled dock widget
+ Tabs
+ Table view
+ Toolbar
+ Tree view
+ Typography

### UI 2.0 overview

From Lumberyard 1.25 onward, developers can tap Lumberyard's custom Qt widget library to build their own developer tools and to reshape existing ones so they fit in with the rest of the Lumberyard Editor's experience. We have layered a set of styles and interaction patterns on top of the Qt framework — the C++-based library that Lumberyard depends on for its UI. To learn more about how UI 2.0 operates and about UI component development, see the [Amazon Lumberyard UI Extensions Guide]

### Review the UI 2.0 components

Before starting, confirm that Lumberyard 1.25 or later is installed on your machine.

**To review the UI components**

1. Open File Explorer and head to your build directory. (For instance, **C:\{your-lumberyard-installation-path}\{version}\dev\Bin64vc141\** or **Bin64vc142\**.)
![[Image NOT FOUND]]

1. Double-click **AmazonQtControlGallery.exe** to launch the `UI 2.0 Qt Control Gallery` app.
![[Image NOT FOUND]]

1. Page through with the main dropdown menu. For each component, the right column gives a live preview of how that widget behaves inside the Lumberyard Editor or your own tool, while the left column shows the code that produced it.
**Note**
The Gallery does not walk you through setting up a window for your tool or explain the basics of how the Qt library works. Its main goal is to demonstrate the attributes of the Lumberyard Component Gallery.

## Managing UI Anchors and Offsets

### Managing UI Anchors and Offsets

The anchor and offset settings on the **Transform2D** component let you size and position a UI element relative to the edges of its parent. Every element is required to carry the **Transform2D** component.

Defined by the parent's edges, anchor values always run from `0.00%` to `100.00%`. Offsets, measured in pixels, are taken relative to the anchors.

Anchors and offsets come in handy across a number of cases:
+ Keeping a fixed amount of padding between an element and its parent's edges even as the parent's size changes
+ Pinning an element to one of its parent's corners regardless of how the parent's size or position shifts
+ Building resolution-independent UI elements

As one example, you can keep an element covering the full screen no matter what resolution the screen uses.

**To configure an element's anchors**

1. Within the **Hierarchy** pane of the [**UI Editor**](ui-editor-using.md), pick the element whose anchors you intend to change.

1. Over in the **Properties** pane, beneath **Transform2D**, pick one of the frequently used anchor placement presets.

1. Pin to the parent's center, a corner, or a point partway along an edge, leaving size untouched.

1. Pin to the left edge, the middle, or the right edge, with vertical size tracking the parent.

1. Pin to the top edge, the middle, or the bottom edge, with horizontal size tracking the parent.

1. Anchor every edge of the element to the parent so that both horizontal and vertical size track the parent. With this preset an element stays full screen even when the resolution changes, provided the canvas is its parent.
![Image not found]

**To further edit (fine tune) an element's anchors**
Within the **Properties** pane, beneath **Transform2D**, set the following under **Anchors** as needed:
+ For **Left**, enter a value between `0.00%` and `100.00%`.
+ For **Right**, enter a value between `0.00%` and `100.00%`.
+ For **Top**, enter a value between `0.00%` and `100.00%`.
+ For **Bottom**, enter a value between `0.00%` and `100.00%`.

Think of each anchor's position as a point on a grid, expressed as a percentage of the parent's edge lengths from left to right and top to bottom. To hold the element's size fixed (so it doesn't grow or shrink with the parent) while still anchoring it to a given horizontal or vertical point relative to the parent, give the top and bottom (or the left and right) anchors matching numbers. Anchors set this way are described as together.

If instead you want, say, the element's left and right edges to each hold a set percentage of the parent and to resize as the parent resizes, give those anchors different numbers. Anchors set this way are described as split.

![Image not found]

**To edit an element's position and size**
Within the **Properties** pane, beneath **Transform2D**, adjust the **Offsets** as needed:
With the element's anchors together, do the following:
+ For **X Pos**, type a pixel value, positive or negative; it nudges the horizontal offset against the left-right anchor.
+ For **Y Pos**, supply a positive or negative pixel value, which nudges the vertical offset against the top-bottom anchor.
While anchors stay together, the parent's size drives only the element's position, never its size. So you're free to size the element yourself, and it stays fixed for as long as the anchors remain together.
+ For **Width**, enter a value in pixels.
+ For **Height**, enter a value in pixels.
With the element's anchors split, do the following:
+ For **Left**, type a pixel value, positive or negative; it nudges the size offset against the element's left anchor.
+ For **Right**, supply a positive or negative pixel value that nudges the size offset against the element's right anchor.
+ For **Top**, give a pixel value, positive or negative; it nudges the size offset against the element's top anchor.
+ For **Bottom**, type a positive or negative pixel value, nudging the size offset against the element's bottom anchor.

**To edit an element's pivot, rotation, and scale**
Within the **Properties** pane, beneath **Transform2D**, set the following under **Pivot**, **Rotation**, and **Scale** as needed:
+ For **Pivot**, choose a pivot preset or type X and Y values where `0` and `1` stand for the element's edges.
+ For **Rotation**, enter a value in degrees.
+ For **X Scale**, enter a value that multiplies the element's width.
+ For **Y Scale**, enter a value that multiplies the element's height.
+ Pick **Scale to Device** when you want the UI element and its children to scale along with the device resolution.

**Note**
An element rotates around, scales from, and has its position measured from its pivot point. That pivot point isn't confined to the element's borders, so you can drop it outside the element entirely.

**Example: Using Anchors to Resize an Element Relative to its Parent**
The example below relies on anchors to scale the element against its parent. The layout column of buttons resizes as needed so it stays on screen. Since that layout column of buttons leaves **Scale to Device** off, the button text keeps its size while the parent button grows or shrinks.

**Note**
The text element can be [configured](ui-editor-components-text.md) on its own.

These are the settings on the layout column of buttons.

**Layout Column element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 20%, Top = 6%, Right = 80%, Bottom = 94% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Scale to device | None (not selected) |

![Using anchors to resize buttons to stay on the screen.]

## Asset Drag and Drop

### Asset Drag and Drop

Existing assets can be dragged out of the **[Asset Browser](asset-browser-intro.md)** and dropped onto the **UI Editor's** viewport, hierarchy pane, properties pane, or even an individual property field. It's a handy shortcut for spinning up new entities and assets to use in the **UI Editor**.

**Dragging assets associated with components**
+ Any asset tied to a component — a Script Canvas file or a Lua script file, for instance — can be dropped onto the **UI Editor** viewport or hierarchy pane.

Dropping an asset from the **Asset Browser** onto the *viewport* makes the **UI Editor**:
  + Create a fresh entity wherever the cursor is.
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

Dropping an asset from the **Asset Browser** onto the *hierarchy pane* makes the **UI Editor**:
  + Create a new entity as the child of an existing parent — unless you drop directly onto an entity, in which case the component is simply added to that entity and no new one is made. Hold **Shift** during the drop to bypass this, which instead creates a new entity as a child of the existing one.
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

Dropping an asset from the **Asset Browser** onto the *properties pane* makes the **UI Editor** do the following to every selected entity:
  + Attach the matching component, the one whose icon sits beside the asset in the **Asset Browser**.
  + Set that asset on the component's property.

**Dragging UI slice assets**
+ Any slice asset made up solely of UI entities can be dropped onto the **UI Editor** viewport or hierarchy pane.

Dropping a UI slice asset from the **Asset Browser** onto the *viewport* makes the **UI Editor**:
  + Spawn a new entity from the dragged slice right where the cursor is.

Dropping a UI slice asset from the **Asset Browser** onto the *hierarchy pane* makes the **UI Editor**:
  + Spawn a new entity from the dragged slice as a child of an existing parent, matching wherever you dropped it in the hierarchy.

**Dragging UI Canvas assets**
+ Pull UI Canvas assets from the **Asset Browser** over to the **UI Editor**, which opens them up for editing.

**Dragging assets to property fields**
+ To set an asset on a component's property, drop it from the **Asset Browser** straight onto that component's asset property field over in the properties pane.

## Checkbox

### Checkbox

Add the **Checkbox** component to an element to give it check box behavior. You'd usually put it on an element holding two visual children: one shown while the box is selected and another shown while it's cleared.

![Image not found]

For in-game examples of finished canvases that use the **Checkbox** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **CheckBox**. There you can look at color targets, check box interaction areas, and on/off elements. Hit **Esc** to leave the game.

To open those same canvases in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\CheckBox` directory. The canvases you can open are:
+ `Area.uicanvas` – Examples of different check box interaction areas
+ `ColorTargets.uicanvas` – Examples of different color targets when interacting with the check box
+ `OnOff.uicanvas` – Examples of different check box on and off elements

A ready-made **Checkbox** element can be pulled from the slice library. Doing so drops a basic check box — text reading "Checkbox" plus a check image for the box — straight into your **Hierarchy** pane.

**To add a Checkbox element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **Checkbox**.

**To edit a check box component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **Checkbox** and set the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements**, **On**
Pick an element from the list to name the entity shown while the check box state is `on` (selected).
**Elements**, **Off**
Pick an element from the list to name the entity shown while the check box state is `off` (cleared).
**Value, Checked**
Tick the box to set the check box's starting state.
**Actions**, **Change**
Type a string; the UI canvas dispatches it as an action whenever the check box's state shifts.
**Actions**, **On**
Type a string that the UI canvas emits as an action once the check box flips to `on` (selected).
**Actions**, **Off**
Type a string that the UI canvas fires as an action once the check box flips to `off` (cleared).

## Sliced Image Type

### Sliced Image Type

To resize certain images smartly, Lumberyard relies on slice resizing. Take the image below: widening it with ordinary resizing distorts the corners and edges.

![Image with corner detail.]

![Scaled without slice scaling.]

Slice resizing carves an image into nine sections that scale so the borders and corner details stay intact, sidestepping the distortion plain image scaling produces.

Here's how each section gets resized:
+ Both axes scale for the center section
+ No scaling at all happens on the corners
+ Only horizontal scaling applies to the top and bottom edges
+ Only vertical scaling applies to the left and right edges

For images carrying borders and detailed corners — rounded-corner buttons being a typical case — slice resizing is the right tool.

![Scaling of each section in slice scaling.]

![Scaled with slice scaling.]

The [Sprite Editor](ui-editor-sprite-editor.md) lets you reposition the sections by dragging the dotted lines across the preview image.

**Tip**
Your changes can be seen live. For that, switch the **Image** component's **ImageType** property to **Sliced** before opening the **Sprite Editor**.

![Select Sliced as your ImageType.]

![Preview your sliced image.]

## UI Components

### UI Components

What a UI element is and does comes from its UI components. Every element, for instance, carries a **Transform2D** component that sets its position, rotation, size, and scale. Adding more components gives an element more properties — the image component, say, lends it color or texture. Each UI element supports one visual component (image or text), one interactive component (button, check box, scroll box, slider, or text input), and one layout component (layout column, layout row, or layout grid). On top of those you can attach any combination of the rest: dynamic components, tooltips, tooltips display, mask, and fader.

**Topics**
+ [Working with UI Components](ui-editor-working.md)
+ [Transform2D Component](ui-editor-components-transform.md)
+ [Visual Components](ui-editor-components-visual.md)
+ [Interactive Components](ui-editor-components-interactive.md)
+ [Layout Components](ui-editor-components-layout.md)
+ [Tooltip Components](ui-editor-components-tooltips.md)
+ [Dynamic Components](ui-editor-components-dynamic.md)
+ [UISpawner Component](ui-editor-components-spawner.md)
+ [Other Components](ui-editor-components-other.md)

## Actions

### Actions

With the **Actions** properties you can fire off a chosen event whenever one of the listed actions takes place. Enter a string against an action, and when that action happens — for example, when a player begins to pause on the element — the string you entered is dispatched as an action.

Strings can be entered for these actions:
+ **Hover start**
+ **Hover end**
+ **Pressed**
+ **Release**

![Image not found]

## Auto Activate

### Auto Activate

The **Auto Activate** setting is meant for interactive elements that stay active once pressed — namely the slider, scroll bar, scroll box, and text input.

With Auto Activate turned on, an element switches itself on the instant you navigate to it with the directional keys and switches off the instant you navigate away with them. There's no need for the user to press **Enter** and **Back** to activate or deactivate it.

Take care to design the UI so a user can't end up trapped on an activated element. A horizontal slider set to auto-activate, for example, shouldn't sit beside another interactive element on its left or right, because pressing left or right while the slider is active drags the slider handle instead.

## Button

### Button

Add a **Button** component to an element to give it button behavior.

![Image not found]

For an in-game example of a finished canvas using the **Button** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **Button**. There you can see the various button styles you're able to build. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, open `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Button\Styles.uicanvas`.

Keep these points in mind:
+ This component is usually placed on an element that has an image component; without a visual or image component present, many of the button's properties do nothing.

+ To put a text label on a button, add a child element carrying a text component.

+ To set borders on a sliced image type, open the **Sprite Editor** by clicking the arrow (open-in) ![Image not found] beside **Sprite path**.

A ready-made **Button** element can be pulled from the slice library. Doing so drops a basic button reading "Button" straight into your **Hierarchy** pane.

**To add a Button element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **Button**.

**To edit a button component**
In the [**UI Editor**](ui-editor-using.md) **Properties** pane, open **Button** and set the following as needed:
****Interactable****
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
****Actions**, **Click****
Type a string; the UI canvas dispatches it as an action the moment the button is clicked.

## Draggable

### Draggable

Add the **Draggable** component to a UI element to let it be moved around the screen from one spot to another. Pair the **Draggable** component with the **DropTarget** component so a drag can begin on the draggable element and finish on the drop target element. Drag-and-drop turns up often in UI screens — an inventory system is one example.

Since drag-and-drop behavior varies by game, the **Draggable** and **DropTarget** components are built to work alongside scripting or C++ that spells out what the drag and the drop should do.

![Image not found]

To attach the draggable component to a UI element, go through the **Add Component** menu in the **Properties** pane.

The picture below shows a **Draggable** component example in which color has been wired into the state actions for **Drag States**.

![Image not found]

As an interactive component, the **Draggable** component carries the standard [interactive properties](ui-editor-components-interactive-properties.md).

**To edit a Draggable component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **Draggable** and set the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Drag States**
For any given drag state, define how this element and its children look in terms of color, alpha, sprite, or font.
While it isn't being dragged, an element with a draggable component falls back on the interactable states (pause on, pressed, and disabled).
Once it is being dragged, though, the draggable component picks up three more states:
+ **Normal** – The automatic state the moment a drag begins.

+ **Valid** – Generally used while the draggable component pauses over a valid drop target. A script you write, or C++ that hooks into the `UiDropTargetNotificationBus` and watches for the `OnDropHoverStart` method, decides this state.

+ **Invalid** – Generally used while a draggable component pauses over an invalid drop target. A script you write, or C++, decides this state. When a valid drag state fires, a notification goes out automatically over the `UiDropTargetNotificationBus`.

A script or C++ can drive the **Draggable** component's drag state through the `UiDraggableBus`. It can likewise set the **DropTarget**'s drop state to show the user which drop targets are valid.
For a simple drag Lua script example, open `DraggableElement.lua` in `Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\DragAndDrop`.
