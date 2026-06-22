# Working With Ui Components, Working With Ui Slices, Creating A Cascaded Ui Slice, Creating A Ui Slice ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Working with UI Components; Working with UI Slices; Creating a Cascaded UI Slice; Creating a UI Slice; Creating a Detached UI Slice; Flagging Dynamic Slices; Instantiating a UI Slice; Editing Slices in a New Tab; Adding New Fonts; Creating Font Families; Ebus Request Bus Interface; Vegetation Layer Spawner Properties; Random Placement Using the Vegetation Distribution Filter.

## Working with UI Components

### Working with UI Components

The **UI Editor** lets you add and remove components, point component properties at UI elements, and otherwise manage components.

**Topics**
+ [Adding or Deleting Components](#ui-editor-add-delete)
+ [Referencing UI Elements](#ui-editor-referencing-ui-elements)
+ [Managing UI Components](#ui-editor-managing)

### Adding or Deleting Components

Adding and removing components happens in the [UI Editor](ui-editor-using.md).

**To add a component to an element**

1. Within the **UI Editor**, pick an element in the **Hierarchy** pane or the Viewport.

To target several elements together, hold **Ctrl** while selecting.

1. Pick any one of these:
   + At the top of the **Properties** panel, click **Add Component**.
   + Right-click within the **Properties** panel and choose **Add Component**.

1. Pick the component to attach: image, text, button, check box, slider, text input, scroll box, fader, mask, layout column, layout row, or layout grid.

1. Refer to the instructions for whichever component you're adding.

**To delete a component from an element**

1. Within the **UI Editor**, pick an element in the **Hierarchy** pane.

1. Within the **Properties** panel, right-click the component and click **Remove**.

### Referencing UI Elements

For some component properties you can name a UI element. As an example, you can name UI elements for **Lua Script** properties.

A UI element becomes a property either by dragging it into the property field or via the pick object button.

**To drag a UI element into a property**
+ Within the **UI Editor**'s **Hierarchy** panel, pick an element and drag it onto the component property over in the **Properties** panel.

**To use the pick object button to reference a UI element**

1. Within the **Properties** panel, beside the property you're assigning an element to, click the pick object button.

1. Pick the element you want, from either the viewport or the **Hierarchy** panel.

The property then fills in with the UI element name.

**To clear the element name from the property**
+ Within the **Properties** panel, beside the property name, click **x**.

After a UI element is named as a property, you can jump to that element from the **Properties** panel.

**To select a UI element from the **Properties** panel**
+ Within the **Properties** panel, double-click the element name.

### Managing UI Components

The context menu in the **Properties** panel lets you add, remove, cut, copy, and paste components.

**To manage components from the context menu**

1. Within the **Hierarchy** panel, pick the UI element.

1. Within the **Properties** panel, either right-click the component or click the menu button in its header. Then pick one of these:
   + **Add component** – Attach a component to the element
   + **Delete component** – Take a component off the element
   + **Cut component** – Cut a component from one UI element so it can be pasted onto another
   + **Copy component** – Copy a component from one UI element so it can be pasted onto another
   + **Paste component** – Paste a component copied from one UI element onto another

The context menu can also act on several components at once.

**To perform actions on multiple components**

1. Hold **Ctrl** to pick several components, then right-click to bring up the context menu.

1. Pick an action.

**Note**
The **Element** and **Transform2D** components get added to a UI element automatically and can't be taken off the component list.
Certain actions are grayed out depending on context. For example, with nothing copied you can't paste a component.

## Working with UI Slices

### Working with UI Slices

The UI system is built on slices technology, a cascaded data management scheme for entities. It resembles the slice technology the main Lumberyard Editor relies on, though the UI system's interface and a few of its requirements differ slightly.

For more on component entity system slices, see [Working with Slices](component-slices.md).

**Topics**
+ [Creating a UI Slice](ui-editor-working-slices-creating.md)
+ [Instantiating a UI Slice](ui-editor-working-slices-instantiating.md)
+ [Creating a Cascaded UI Slice](ui-editor-working-slices-cascaded.md)
+ [Creating a Detached UI Slice](ui-editor-working-slices-detached.md)
+ [Modifying a UI Slice and Pushing Changes](ui-editor-working-slices-modifying.md)
+ [Editing Slices in a New Tab](ui-editor-working-slices-newtab.md)
+ [Flagging Dynamic Slices](ui-editor-working-slices-dynamic.md)

## Creating a Cascaded UI Slice

### Creating a Cascaded UI Slice

A cascaded slice is one that holds instances of other slices. Beyond holding entities of their own, cascaded slices can store overrides for both component and entity properties.

When you build a cascaded slice, the UI system keeps references to the slices that act as its child entities. So, for example, an image slice might serve as parent while a text slice serves as child; select both and form a cascaded slice named `Button`. Every instance of `Button` you spin up then references both the image slice and the text slice. Push a font change to the text slice afterward and it ripples through every `Button` instance plus any other instances of that text slice.

**To create a cascaded slice**

1. Pick the root of a set of elements. The child entities beneath that root can be individual elements, slices, or some mix.
**Note**
When your root isn't already in a slice and you want to preserve child slice references, you have to select the child slices in this step too. Selecting only the root leaves just one option: **Make New Slice from Selection**, which produces a detached UI slice (flattening child references).

1. Right-click the selection and pick **Make Cascaded Slice from Selected Slices & Entities**.

1. Save the cascaded slice under a descriptive name.

## Creating a UI Slice

### Creating a UI Slice

A slice may hold any number of UI elements. Every UI element in a slice, however, has to live within a single parent element.

You needn't select every element bound for the new slice. Selecting just one element pulls all of its children into the slice as well.

**To create a UI slice**

1. Within the **UI Editor**, in the **Hierarchy** pane or the viewport, pick the top-level parent entity to include in the slice.

1. Right-click that parent entity and pick **Make New Slice from Selection**.

1. Save the slice under a descriptive name.
**Tip**
Since you may end up with many slices for different purposes, we suggest naming them meaningfully and arranging them deliberately across directories and subdirectories.

For a slice to appear in the slice library **New**, **Element** menu, save it within the `UI/Slices/Library` directory. That directory sits either in the project root or inside any enabled gem's asset root. Putting a slice in the library menu makes it a handy, reusable building block for your canvases.

Slices made in the **UI Editor** carry the same `.slice` extension as those made in the main Lumberyard Editor. Even so, you can't instantiate inside the **UI Editor** a slice you created in the main Lumberyard Editor; attempting it makes Lumberyard show a warning. For smoother workflow, keep your UI slices in a different directory from your main Lumberyard Editor slices.

## Creating a Detached UI Slice

### Creating a Detached UI Slice

A detached UI slice can be made from an existing UI slice instance. Creating one has the UI system strip away—flatten—every reference to child slices. Carrying the button example forward from the previous section, suppose you saved the image slice instance together with its child text slice instance as a detached slice called `Button2`. That detached `Button2` references no other slices; it's simply a slice holding two entities. A change pushed to the text slice afterward wouldn't touch the text inside any `Button2` instance.

**To create a detached UI slice**

1. Pick the root of a set of elements, or a root plus one or more child entities. The child entities under that root may be individual elements, slices, or a blend of both.

1. Right-click the selection and pick **Make Detached Slice from Selected Entities**.
**Note**
When any of your selected elements are slice instances, two options surface: **Make Detached Slice from Selected Entities** and **Make Cascaded Slice from Selected Slices & Entities**.

1. Save the slice under a descriptive name.

## Flagging Dynamic Slices

### Flagging Dynamic Slices

A slice marked dynamic works like any other slice, with the added ability to be instantiated at runtime.

You mark a slice dynamic from the **Asset Browser**.

**To flag a slice as dynamic**
+ Right-click the `.slice` file and pick **Set Dynamic Slice**.

To spawn a UI slice at runtime, put the **UiSpawner** component on a UI element. That makes the system spawn a dynamic slice automatically on activation, and it also exposes a bus to Lua and C++ so the slice can be instantiated on demand.

## Instantiating a UI Slice

### Instantiating a UI Slice

You can drop an instance of a slice into your UI canvas.

**To instantiate a slice**
Within the **UI Editor**, pick any one of these:

1. Pick **New**, **Element from Slice Browser**. A file browser opens for you to choose the slice file.

1. Pick **New**, **Element from Slice Library**. A hierarchical menu appears listing every slice under `\UI\Slices\Library`.

## Editing Slices in a New Tab

### Editing Slices in a New Tab

While editing a UI slice instance inside a canvas, the context menu's **Push to Slice** sends along whichever local changes you select. For simplicity, though, you might prefer to edit the slice within its own context. One approach: spin up an empty UI canvas, then instantiate the slice into it for editing. The **UI Editor** streamlines this with its **Edit slice in new tab** feature.

**To edit a slice in a new tab**

1. Within the **Hierarchy** pane, right-click a slice element.

1. Pick **Edit slice in new tab** and then pick the slice you'd like to edit. Several choices show up only when the selected element is an instance of a cascaded slice.

The chosen slice opens in a fresh tab labeled **Slice: **slice name****.

1. Edit the slice in that new tab.
**Note**
Any elements you add to the slice have to be children of the slice instance. Elements placed outside the slice instance won't be saved, since this is just a temporary canvas for editing the slice.

1. Once done, pick **File**, **Save Slice** to write your changes back to the slice.

## Adding New Fonts

### Adding New Fonts

Each new font you add calls for these files:
+ A font asset – a True Type Font (`.ttf`) or Open Type Font (`.otf`) file
+ A font `.font` file that describes the asset

**To add a new font to your UI**

1. Save the font asset (the `.ttf` or `.otf` file) into your game project directory, for instance `dev\SamplesProject\Font`.

1. Copy an existing `.font` file into your game project's `Font` directory. For reference, these directories (shipped with the Lumberyard project) hold `.font` files:
   + `dev\Engine\Fonts\`
   + `dev\SamplesProject\Fonts\`

1. Rename the `.font` file (keeping the `.font` extension intact). Use whatever descriptive, fitting name suits your purposes.

1. Open the `.font` file and change the following line so it points at your font asset's file name.

```
   <font path="yourFont.ttf" w="512" h="256"/>
   ```

Once the Asset Processor has handled your font assets, you can pick your font by [loading the font `.font` file](ui-editor-components-text.md) inside the **UI Editor** for any text component.

## Creating Font Families

### Creating Font Families

Several font assets can be grouped together into a single font family.

Below is a sample `.fontfamily` file.

```
<fontfamily name="MyFontFamily">
    <font>
        <file path="myfontfamily-regular.xml" />
        <file path="myfontfamily-bold.xml" tags="b" />
        <file path="myfontfamily-italic.xml" tags="i" />
        <file path="myfontfamily-bolditalic.xml" tags="b,i" />
    </font>
</fontfamily>
```

The UI system reads these font family definitions to decide which font asset to apply as it styles text. The asset types you can combine are:
+ **Unstyled** – Font for text with no styling. In the example above, that's `myfontfamily-regular.xml`.
+ **Bold** – Font for text styled bold.
+ **Italic** – Font for text styled italic.
+ **Bold-Italic** – Font for text styled both bold and italic.

### Font Family File XML

You can build a new font family file either by starting a fresh, empty plain text file and typing the contents, or by editing an existing font family file.

**To add a new font family file to your UI**

1. To make a new font family file, pick any one of these:
   + Open Notepad (or a similar program) and save an empty text file with the `.fontfamily` extension.
   + Copy an existing `.fontfamily` file into your game project's `Fonts` directory.

1. Give your `.fontfamily` file a fitting name (keep the `.fontfamily` extension).

1. Open your `.fontfamily` file and edit its contents to set up the font family.

For example:

```
   <fontfamily name="MyFontFamily">
       <font>
           <file path="myfontfamily-regular.xml" />
           <file path="myfontfamily-bold.xml" tags="b" />
           <file path="myfontfamily-italic.xml" tags="i" />
           <file path="myfontfamily-bolditalic.xml" tags="b,i" />
       </font>
   </fontfamily>
   ```

Once the Asset Processor has handled your font assets, any text component can adopt the family: inside the **UI Editor**, set the `*.fontfamily` file as its font. For styling text with the family, consult [Text Styling Markup](ui-editor-components-text.md#ui-editor-component-text-styling-markup).

The `.fontfamily` file is XML. For it, the UI system supports the following tags and attributes:

Tag: `fontfamily`
**Attribute**: `name`
The font family's unique name. Each font family name in a project has to be unique, and a `.fontfamily` file may carry just one `fontfamily` tag. You're free, though, to reuse the same font XML files (set by the file tag) across multiple font families.

Tag: `font`
Container tag for the `file` tag.
**Attribute**: `lang`
The language the font files tie to. The files load only when the named language is in use, which lets one font family swap fonts and styling by language.

Tag: `file`
**Attribute**: `path`
The path to the font XML, a TTF or OTF file. Express it relative to where the font family file lives. One font asset may be cited over and over inside a single family and across several families.
**Attribute**: `tags`
This tag is optional. Leave it off and this font file applies when no styling is in effect.
Values:
+ **b** – indicates ** bold tag
+ **i** – indicates * italic tag
+ **b,i** – indicates when both ** bold and * italic tags are applied

## Ebus Request Bus Interface

### Ebus Request Bus Interface

`Vegetation::SpawnerRequestBus` and `Vegetation::AreaInfoBus` are the interfaces that the **Vegetation Layer Spawner** component relies on.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

To talk to other components in your game, call the request functions below over the EBus interface.

The following EBus requests go with the `Vegetation::SpawnerRequestBus` interface.

****

| Request Name | Description | Parameters | Return | Scriptable? |
| --- | --- | --- | --- | --- |
| GetAreaPriority | Returns the vegetation area's priority within the layer; larger numbers rank higher. | None | Float | Yes |
| SetAreaPriority | Assigns the vegetation area's priority within the layer. | Float | None | Yes |
| GetAreaLayer | Returns the layer the vegetation area belongs to. | None | Float | Yes |
| SetAreaLayer | Assigns the layer for the vegetation area. | AreaLayer | None | Yes |
| GetAreaProductCount | Returns how many instances are currently spawned in the vegetation area. | AZ::u32 | None | Yes |
| GetInheritBehavior | Returns the Inherit Behavior setting, which governs whether a parent entity's shapes, modifiers, and filters reach this area. | Bool | None | Yes |
| SetInheritBehavior | Assigns the Inherit Behavior setting. | None | Bool | Yes |
| GetAllowEmptyMeshes | Returns the Allow Empty Meshes setting, which governs whether empty meshes from the Vegetation Asset List spawn as empty spaces. | Bool | None | Yes |
| SetAllowEmptyMeshes | Assigns the Allow Empty Meshes setting. | None | Bool | Yes |
| GetFilterStage | Returns the filter stage. With PreProcess, vegetation filters run ahead of vegetation modifiers; with PostProcess, they run after. | FilterStage | None | Yes |
| SetFilterStage | Assigns the filter stage. | None | FilterStage | Yes |

The following EBus requests go with the `Vegetation::AreaInfoBus` interface.

****

| Request Name | Description | Parameters | Return | Scriptable? |
| --- | --- | --- | --- | --- |
| GetPriority | Returns the layer and area priorities folded together into one global priority value. | None | Float | Yes |
| GetEncompassingAabb | Returns the axis-aligned bounding box covering the whole vegetation area. | None | AZ::Aabb | Yes |
| GetProductCount | Returns how many instances are currently spawned in the vegetation area. Identical to GetAreaProductCount. | None | AZ::u32 | Yes |
| GetChangeIndex | Returns a counter that climbs with every refresh of the spawner area since it was created. | None | AZ::u32 | Yes |

## Vegetation Layer Spawner Properties

### Vegetation Layer Spawner Properties

These are the properties carried by the **Vegetation Layer Spawner** component:

****

| Name | Description |
| --- | --- |
| Override Preview Settings | Determines whether the preview draws from your custom settings or the defaults. Turning it on reveals extra related properties. |
| Pin Preview to Shape | The shape entity you name fixes where the preview sits and how big it is. Clearing the target entity reveals Preview Position and Preview Size. |
| Preview Position | Sets a world-space offset for the center of the box, which is sampled to fill the preview window. |
| Preview Size | Sets a world-space scale for the box dimensions that the preview windows sample for their values. |
| Constrain to Shape | When on, restricts the preview widgets to content inside the component's shape rather than letting it fill the whole image. |
| Layer Priority | Sets a top-level priority, or depth, that orders and processes vegetation against other layers. Every foreground layer is handled and may plant vegetation ahead of all background layers. |
| Sub Priority | Sets a priority that orders and applies vegetation areas sharing a layer. Higher-priority vegetation layers run before lower-priority ones. |
| Inherit Behavior | Lets certain vegetation layer components draw on the filters and modifiers attached to a parent entity within a vegetation layer blender hierarchy. |
| Allow Empty Meshes | Lets unspecified or invalid meshes plant and stake out space. Spawners normally plant only visible vegetation instances, which take up space and block other vegetation from planting. By default, unspecified or invalid meshes are skipped. |
| Filter Stage | Sets when vegetation filters run. Individual vegetation filters may override it. For more information, see the text following this table. |

On the **Filter Stage** property, the **PreProcess** option processes faster than **PostProcess**, which instead favors accuracy.
+ **PreProcess** – Runs vegetation filters ahead of modifiers. Fewer instances then reach the modifiers, which usually speeds things up. The catch is that modifiers affecting slope, altitude, and the like might change the very criteria that would have filtered an instance out, since filtering first means the modified data never gets re-checked.
+ **PostProcess** – Runs vegetation modifiers ahead of filters. Every candidate instance therefore passes through the modifiers before filters strip them away. The extra math makes this path slower, but it guarantees that vegetation whose filter criteria changed is filtered out correctly.

**Example**
Suppose a **Vegetation Altitude Filter** is configured to drop vegetation below 32 meters, while a **Vegetation Position Modifier** shifts vegetation 5 meters to the left, and the starting **Vegetation Layer Spawner** sits in a box at 32 meters. Under **PreProcess** (A), the filter runs first and the modifier then nudges vegetation left into the canyon. Under **PostProcess** (B), the modifier slides vegetation left into the canyon first, after which the filter runs and removes whatever falls below 32 meters.

![[Filter Stage with PreProcess option and PostProcess option.]]

## Random Placement Using the Vegetation Distribution Filter

### Random Placement Using the Vegetation Distribution Filter

By capping how much vegetation the **Vegetation Layer Spawner** component puts down, the **Vegetation Distribution Filter** component produces a randomly-placed appearance.

Before you run through the procedure below, make sure you have:
+ At least one asset defined in your vegetation layer.
+ An entity holding a gradient component. For instructions, see [Creating a Gradient Entity](vegetation-random-distribution-selection.md#create-gradient-entity).

**To create random distribution**

1. In the **Entity Outliner**, pick the entity that holds the **Vegetation Layer Spawner** component.

1. Over in the **Entity Inspector**, hit **Add Component**, then pick **Vegetation Distribution Filter**.

1. Within the **Vegetation Distribution Filter** component's properties, click the target button next to **Gradient Entity Id**.

1. Back in the **Entity Outliner**, choose the **Gradient** entity.

1. (Optional) Tune the **Threshold Min** and **Threshold Max** values to set how much of the gradient shows through in the vegetation.
