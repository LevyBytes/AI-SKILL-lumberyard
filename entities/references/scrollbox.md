# Scrollbox, Uispawner Component, Text, Textinput ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: ScrollBox; UISpawner Component; Text; TextInput; Transform2D Component; Working with UI Canvases.

## ScrollBox

### ScrollBox

A **ScrollBox** component lets you show content—images or text, say—inside a scrollable region.

It's commonly used together with a mask component, which conceals whatever falls outside the masked region.

For in-game examples of finished canvases that use the **ScrollBox** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **ScrollBox**. The examples cover assorted scrolling and snapping choices, nested scroll boxes, and how scroll boxes interact with other components. To quit, press **Esc**.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\ScrollBox` directory. The canvases you can open are:
+ `Interactions.uicanvas` – How scroll boxes play with other interactive components
+ `Nested.uicanvas` – Scroll boxes placed inside one another
+ `Scrolling.uicanvas` – The range of scrolling modes: horizontal, vertical, 2D, and unconstrained
+ `Snapping.uicanvas` – The range of snapping modes

A prebuilt **ScrollBox** element is available from the slice library. Adding one creates mask, content, and image elements nested under it in your **Hierarchy** pane automatically.

**To add a ScrollBox element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), choose **New**, **Element from Slice Library**, **Scrollbox**.

The element called **ScrollBox** (1) carries the **ScrollBox** component (2). You can assign an image to that **ScrollBox** element's **Image** component (3), which serves as the visual frame around the scroll box. Since the mask element and its children render in front of the scroll box element, only the edges of that image on the **ScrollBox** component remain visible. Grow or shrink the visible portion of this image by tweaking the offsets in the mask element's [**Transform2D**](ui-editor-anchors.md) component.

The element called **Mask** carries a [**Mask**](ui-editor-components-mask.md) component, which forms the viewport you see the content through. For a custom mask, assign an image to that **Mask** element's **Image** component. Content renders within the mask's visible region, while the mask's transparent region hides it.

**To edit a scroll box component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **ScrollBox** and adjust the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Content**, **Content element**
Choose the element from the list that holds the content shown inside the scroll box.
**Content**, **Initial scroll offset**
Type how far the content element's pivot point starts out from the parent element's pivot point.
**Content**, **Constrain scrolling**
Tick the box to stop content from scrolling past its own edges.
**Content**, **Snap**
Choose a snapping mode:
+ **None** – No snapping.

+ **To children** – On releasing a drag, the content element shifts so the nearest child element's pivot point lands on the parent element's pivot point. This is handy for, say, centering a child element in the scroll box once dragging ends.

+ **To grid** – On releasing a drag, the content element's pivot point lands on a multiple of the grid spacing measured from the parent element's pivot point.

**Horizontal scrolling**, **Enabled**
Tick the box to let content scroll horizontally. Rotating the element or its parent rotates the scrolling axis along with it. Horizontal scrolling can run at the same time as vertical scrolling to allow scrolling both ways.
**Horizontal scrolling**, **Scrollbar element**
Choose the element from the list that holds the horizontal scroll bar tied to the scroll box.
**Horizontal scrolling**, **Scrollbar visibility**
Choose how the horizontal scroll bar's visibility behaves:
+ **Always visible** – The bar never disappears.

+ **Auto hide** – The bar disappears whenever it isn't needed, and its size adapts to whether the vertical scroll bar is showing.

+ **Auto hide and resize view area** – Behaves like **Auto hide**, except the view area also shrinks while the bar shows and grows once the bar is gone.

**Vertical scrolling**, **Enabled**
Tick the box to let content scroll vertically. Rotating the element or its parent rotates the scrolling axis along with it. Vertical scrolling can run at the same time as horizontal scrolling to allow scrolling both ways.
**Vertical scrolling**, **Scrollbar element**
Choose the element from the list that holds the vertical scroll bar tied to the scroll box.
**Vertical scrolling**, **Scrollbar visibility**
Choose how the vertical scroll bar's visibility behaves:
+ **Always visible** – The bar stays on screen at all times.

+ **Auto hide** – The bar tucks away when unneeded, sizing itself around whether the vertical scroll bar is shown.

+ **Auto hide and resize view area** – Like auto hide, but the view area contracts while the bar is shown and expands once it's hidden.

**Actions**, **Change**
Set the action fired during dragging each time the position shifts.
**Actions**, **End change**
Set the action fired once a drag motion finishes.

## UISpawner Component

### UISpawner Component

The **UISpawner** component spawns a runtime dynamic [slice](ui-editor-working-slices.md) (`*.dynamicslice`) at an entity's position, optionally shifted by an offset. Paired with scripting, it lets you spawn any dynamic slice whenever you like and produce several instances of the same dynamic slice.

**Contents**
+ [Example UISpawner Component](#ui-spawner-component-example)
+ [UISpawner Component Properties](#ui-editor-components-spawner-properties)
+ [EBus Request Bus Interface](#ui-editor-components-spawner-ebus)
  + [Spawn](#ui-editor-components-spawner-ebus-spawn)
  + [SpawnRelative](#ui-editor-components-spawner-ebus-spawnrelative)
  + [SpawnViewport](#ui-editor-components-spawner-ebus-spawnviewport)
  + [SpawnSlice](#ui-editor-components-spawner-ebus-spawnslice)
  + [SpawnSliceRelative](#ui-editor-components-spawner-ebus-spawnslicerelative)
  + [SpawnSliceViewport](#ui-editor-components-spawner-ebus-spawnsliceviewport)
+ [EBus Notification Bus Interface](#ui-editor-components-spawner-notification-bus)
  + [OnSpawnBegin](#ui-editor-components-spawner-notification-bus-onspawnbegin)
  + [OnSpawnEnd](#ui-editor-components-spawner-notification-bus-onspawnend)
  + [OnEntitySpawned](#ui-editor-components-spawner-notification-bus-onentityspawned)
  + [OnEntitiesSpawned](#ui-editor-components-spawner-notification-bus-onentitiesspawned)
  + [OnTopLevelEntitiesSpawned](#ui-editor-components-spawner-notification-bus-ontoplevelentitiesspawned)
  + [OnSpawnFailed](#ui-editor-components-spawner-notification-bus-on-spawn-failed)

### Example UISpawner Component

Samples Project ships a canvas built around the **UISpawner** component. See [Samples Project](sample-project-samples.md) for details.

**To view an example canvas with a UISpawner component**

1. In Samples Project, choose **File**, **Open**, **UI**, **UiFeatures**.

1. Press **Ctrl+G** to launch the game.

1. Choose **Components**, **Dynamic Components**, **Spawner**. One example is a simple button spawner; another is a more involved radio button spawner.

1. Press **Esc** to leave the game.

The example canvases are also viewable in the **UI Editor**.

**To view the canvases**

1. From Lumberyard Editor, choose **Tools**, **UI Editor**.

1. Browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Spawner` directory.

1. Pick a file and click **Open**.

### UISpawner Component Properties

These are the properties on the **UISpawner** component:

****Dynamic Slice****
Pick the slice asset that gets spawned.

****Spawn on Activate****
When ticked, the chosen slice spawns the moment the component activates.

### EBus Request Bus Interface

The request functions below, used through the **UiSpawnerBus** EBus interface, let this component talk to the rest of your game's components.

For more on the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Spawn

Spawns the UI slice named on the component at the entity's position.

**Parameters**
None

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### SpawnRelative

Spawns the UI slice named on the component at the entity's position, shifted by the given relative offset.

**Parameters**
`Relative` – The offset position from the entity with the spawner component.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### SpawnViewport

Spawns the slice named on the component at the supplied viewport position.

**Parameters**
`Pos` – The viewport position at which to spawn the slice.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### SpawnSlice

Spawns the supplied slice at the entity's position.

**Parameters**
`slice` – Specifies the slice asset to be spawned.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
No

### SpawnSliceRelative

Spawns the supplied slice at the entity's position, shifted by the relative offset.

**Parameters**
`slice` – Specifies the slice asset to be spawned.
`relative` – The offset position from the entity with the spawner component.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
No

### SpawnSliceViewport

Spawns the supplied slice at the supplied viewport position.

**Parameters**
`slice` – Specifies the slice asset to be spawned.
`pos` – The viewport position at which to spawn the slice.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### EBus Notification Bus Interface

The notification functions below, used through the UiSpawnerNotificationBus EBus interface, let this component talk to the rest of your game's components.

For more on the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnSpawnBegin

Signals that the slice has spawned though its entities aren't active yet. The [OnEntitySpawned](#ui-editor-components-spawner-notification-bus-onentityspawned) events are about to fire.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes

### OnSpawnEnd

Signals that a slice finished spawning. It fires a single time per spawn request, after every [OnEntitySpawned](#ui-editor-components-spawner-notification-bus-onentityspawned) event has fired.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes

### OnEntitySpawned

Signals that an entity was made during a spawn. It fires once for each entity produced while a slice spawns.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntity` – Specifies the ID of the spawned entity.

**Scriptable**
Yes

### OnEntitiesSpawned

Hands back the full set of entities made during a spawn. It fires just once per spawn request—after the [OnEntitySpawned](#ui-editor-components-spawner-notification-bus-onentityspawned) calls and before the [OnSpawnEnd](#ui-editor-components-spawner-notification-bus-onspawnend) call.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntities` – Specifies the IDs of the spawned entities.

**Scriptable**
Yes

### OnTopLevelEntitiesSpawned

Hands back the full set of top-level entities made during a spawn. It fires just once per spawn request—after the [OnEntitySpawned](#ui-editor-components-spawner-notification-bus-onentityspawned) calls and before the [OnSpawnEnd](#ui-editor-components-spawner-notification-bus-onspawnend) call.

A top-level entity is one with no parent inside the slice. Usually each slice has a single top-level entity.

**Parameters**
`ticket` – The slice instantiation ticket returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntities` – Specifies the IDs of the spawned top-level entities.

**Scriptable**
Yes

### OnSpawnFailed

Signals that a spawn request did not succeed.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes

## Text

### Text

A **Text** component attaches a text string to an element.

**To try finished, in-game canvases that use text components**

1. From Lumberyard Editor, inside the [Samples Project](sample-project-samples.md), open the UiFeatures level.

1. Press **Ctrl+G** to play the game, then choose, in this order, **Components**, **Visual Components**, and **Text**. The level showcases text alignment, color and alpha, styling markup, overflow and wrapping, and character and line spacing.

1. Press **Esc** to exit the game.

To view the same canvases in the **UI Editor**, browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Text` directory.

The canvases you can open are:
+ `Alignment.uicanvas` – Lining text up within its element rectangle
+ `ColorAlpha.uicanvas` – Applying various colors and transparency levels
+ `StylingMarkup.uicanvas` – Mixing styles, colors, and fonts across one string to restyle text
+ `ImageMarkup.uicanvas` – Tucking images into text
+ `OverflowWrap.uicanvas` – The assorted wrap and overflow choices

Head to the **Properties** pane of the [UI Editor] to set up the **Text** component's options.

**Text Settings**

| Name | Description |
| --- | --- |
| Text | Type the text string you want and press **Enter**. You can layer on [text styling markup](#ui-editor-component-text-styling-markup) too. |
| Enable markup | When ticked, the string is scanned for markup tags. See [Text Markup](#ui-editor-component-text-styling-markup) for details. |
| Color | Click the swatch to pick a different color. |
| Alpha | Drag the slider to an alpha somewhere from **0** to **1**. |
| Font path | Click the button and choose a `.font` file. See [Adding New Fonts](ui-fonts-adding-fonts.md) for details. |
| Font size | Type a size and press **Enter**. |
| Font effect | Pick an effect from the list. Which effects are offered depends on the `.font` file. |
| Horizontal text alignment | Pick **Left**, **Center**, or **Right** to align text against the element's left and right edges. |
| Vertical text alignment | Pick **Top**, **Center**, or **Bottom** to align text against the element's top and bottom edges. |
| Overflow mode | Pick **Overflow** to let text spill past the element's edges. Pick **Clip text** to hide, or clip, whatever runs beyond those edges. |
| Wrap text | Pick **No wrap** to keep text on one line. Pick **Wrap text** to let it break across separate lines. |

### Text Markup

You can dress up your game UI text with bold and italic styling, more than one color, and more than one font, all inside a single string. Embedding images in the text is possible too.

To pull this off, type particular tags straight into the **Text** box alongside your string. The lightweight markup language borrows loosely from HTML.

Using the text styling markup feature requires a font family `*.fontfamily` asset file in the **Font path** setting, not a lone `.font` asset file. For more about adding font families to a project, see [Implementing New Fonts](ui-fonts.md).

**To use text styling markup**

1. In the [**UI Editor**](ui-editor-using.md), give an element on your canvas a **Text** component (or edit one it already has).

1. With that element selected, set its **Font path** property to a `*.fontfamily` file in the **Properties** pane.

1. Type a string carrying markup styling into the **Text** box. The next section has examples.

### Styling Tags and Attributes

**Example**
These are the tags and attributes available for styling text with markup:
**Bold** tag: **

**Italic** tag: *

**Font color** tag: 

**Font face** tag: 

### Image Tag and Attributes

The `<img>` tag embeds an image inside text.

**Example**

```
<img src=”images/icons/button" vAlign="center" height=”fontHeight” scale="1.5" yOffset="5" xPadding="6"/>

<img src=”images/icons/button" vAlign="bottom" height=”100” scale="0.8" yOffset="-3" lPadding="2" rPadding="6"/>
```

Tune your image with the attributes below. Only `src` is mandatory; everything else is optional.

| Attribute | Example | Description |
| --- | --- | --- |
| src | src="images/icons/button" | Asset path of the texture to display. |
| vAlign | vAlign="center" | Where the image sits within the text area. The text area is the full height of the font's tallest glyph. Leave this off and it defaults to `baseline`. |
| height | height="100" | Sets the image height and scales its width to keep the aspect ratio. Leave this off and it defaults to `fontAscent`. |
| scale | scale="0.8" | Multiplies the image by the given scale factor. Omitted, it defaults to 1.0. |
| yOffset | yOffset="-3" | Nudges the image up or down by the given float value in pixels. Omitted, it defaults to `0`. |
| xPadding | xPadding="6" | Puts equal spacing before and after the image by the given float value in pixels. Omitted, it defaults to 0.0. |
| lPadding | lPadding="10" | Puts spacing to the image's left by the given float value in pixels. Omitted, it defaults to 0.0. |
| rPadding | rPadding="2" | Puts spacing to the image's right by the given float value in pixels. Omitted, it defaults to 0.0. |

## TextInput

### TextInput

A **TextInput** component turns an element into something that accepts player input. You'd usually apply it to an element that has an image component plus two text-component child elements—one for placeholder text and one for the entered text.

For in-game examples of finished canvases that use the **TextInput** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **TextInput**. The examples show various kinds of text-input behavior across single and multiple lines. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\TextInput` directory. The canvases you can open are:
+ `Multiline.uicanvas` – Editing text strings that span multiple lines
+ `SingleLine.uicanvas` – Editing a text string on one line

A prebuilt **TextInput** element is available from the slice library. Adding one creates a text input box, a pause-on state, and the placeholder text "Type here..." in your **Hierarchy** pane automatically.

**To add a TextInput element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), choose **New**, **Element from Slice Library**, **TextInput**.

**To edit a text input component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **TextInput** and adjust the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Elements**, **Text**
Choose the element from the list that supplies the text component for the entered text. The list shows child elements carrying text components.
**Elements**, **Placeholder text element**
Choose the element from the list that supplies the text component for the placeholder text. The list shows child elements carrying text components.
**Text editing**, **Selection color**
Click the swatch to pick a different color for the highlighted text.
**Text editing**, **Cursor color**
Click the swatch to pick a different color for the cursor.
**Text editing**, **Max char count**
Type the largest number of characters the text input box allows. Enter `-1` for no limit.
**Text editing**, **Cursor blink time**
Type a value in seconds. Use `0` for no blink, `1` to blink once a second, `2` to blink once every two seconds, and so on.
**Text editing**, **Is password field**
Tick the box and name the replacement character.
**Text editing**, **Clip input text**
Switches the text element's **Overflow mode** to **Clip text** at runtime.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas any time the text input changes, such as when a character is typed or deleted.
**Actions**, **End edit**
Type a text string. It's dispatched as an action on the UI canvas whenever the player clicks away from the text input or presses **Enter**.
**Actions**, **Enter**
Type a text string. It's dispatched as an action on the UI canvas when the player presses **Enter**.

## Transform2D Component

### Transform2D Component

Every UI element you make receives a **Transform2D** component automatically. It establishes where the element sits along with its rotation, size, and scale.

**Topics**
+ [Managing UI Anchors and Offsets](ui-editor-anchors.md)
+ [Scale to Device](ui-editor-transform-scale.md)

## Working with UI Canvases

### Working with UI Canvases

In the **UI Editor**, a canvas works as an invisible background for the elements of your game user interface. After you make one, you can populate it with elements like images, text, and buttons.

**To create a UI canvas**

1. From Lumberyard Editor, click **Tools**, **UI Editor**.

An empty canvas gets created for you by the **UI Editor**.

1. Within the **UI Editor**, add [elements](ui-editor-elements.md), [components](ui-editor-components.md), [slices](ui-editor-working-slices.md), and [prefabs](ui-editor-prefabs.md).

1. Click **File**, **Save As**. Give the canvas a name ending in the `.uicanvas` file extension, then click **Save**.

**Topics**
+ [Navigating the Viewport](ui-editor-navigating-viewport.md)
+ [Changing the Canvas Size](ui-editor-changing-size.md)
+ [Previewing Canvases](ui-editor-previewing-canvas.md)
+ [Configuring Canvas Properties](ui-editor-canvas-properties.md)
+ [Loading Canvases in Lua](ui-editor-loading-canvases-lua.md)
+ [Placing UI Canvases in the 3D World](ui-editor-placing-canvases-3d.md)
+ [Using Texture Atlases](ui-editor-texture-atlases.md)
+ [Debugging UI Canvases](ui-editor-debugging-ui-canvases.md)

The **UI Editor** can hold several canvases open at once, each getting its own tab in the tab bar. The active one is highlighted there; its content fills the viewport while its elements and properties fill the hierarchy and properties panes.

Beyond the usual open, close, and save commands, the **UI Editor**'s **File** menu also lets you:
+ Save all open canvases
+ Close all open canvases
+ Close all but the active canvas
