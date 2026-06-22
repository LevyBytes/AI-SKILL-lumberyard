# Managing Components, Debugging Physx, Anatomy Of A Slice, Working With Dynamic Slices ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Managing Components; Debugging PhysX; Anatomy of a Slice; Working with Dynamic Slices; Dynamic Vegetation Concepts; Dynamic vegetation; Dynamic Vegetation Procedures.

## Managing Components

### Managing Components

The context menu inside the **Entity Inspector** also lets you remove, copy, and reorder an entity's components.

**To manage components from the context menu**

1. Select the entity in the **Entity Outliner** or in the viewport.

1. In the **[Entity Inspector](component-entity-inspector.md)**, right-click the component (or click the menu button in its header) and then choose one of these:
   + **Add component** – Add a component to the entity
   + **Delete component** – Remove a component from an entity
   + **Cut component** – Cut a component from one entity and paste it onto a different entity
   + **Copy component** – Copy a component and then paste it onto the same entity, which creates a duplicate component that you can customize
   + **Paste component** – Copy a component and then paste it onto a different entity
   + **Enable component** – Make a component available
   + **Disable component** – Make a component unavailable
   + **Move component up** – Move a component up the list
   + **Move component down** – Move a component down the list
   + **Move component to top** – Move a component to the top of the list
   + **Move component to bottom** – Move component to the bottom of the list

Dragging individual components also works for arranging them however you like. Order the components on an entity in whatever way makes sense to you; the custom order is stored with the level. Component order has no bearing on how a component behaves.
**Note**
The **[Transform](component-transform.md)** component is added to an entity automatically and cannot be relocated within the component list.
Certain actions are grayed out depending on context. For instance, with nothing copied, you cannot paste a component.

## Debugging PhysX

### Debugging PhysX

The PhysX system gives you the following features for tracking down problems.

**Note**
You have to turn on the [PhysX Debug](gems-system-gem-physx-debug.md) gem first.

**Topics**
+ [PhysX Debug Console Variables](#debugging-physx-console-variables)
+ [Debugging with the ImGui Tool](#imgui-debugging-tool)
+ [Debug Options in the PhysX Configuration](#physx-debugging-configuration)

### PhysX Debug Console Variables

To debug PhysX problems, type in the console variables below.

Sets your debugging preferences. As a recommended best practice, run this console variable command first thing when you start debugging.

**Example**

```
physx_Debug 1
```

The values you can supply are:
+ `1` – Switches on debug visualizations. Out of the box, this turns on the collision shapes and edges of your PhysX entities.
+ `2` – Switches on every configuration option, which brings up all of the visualization options that are available.
+ `3` – Toggles the proximity-based collider visualization, which has effect on mesh colliders only. See [Physics asset colliders](component-physx-collider.md#physics-asset-colliders).
+ `0` – Switches off debug visualizations.

Toggles a visual culling box frame.

**Example**

```
physx_CullingBox 1
```

Resizes the culling box to **100**. Supply **0** to switch culling off.

```
physx_CullingBoxSize 100
```

Opens a connection to the PhysX Visual Debugger. The PhysX Visual Debugger must already be open before you run this command. See [Debugger Configuration](physx-configuration-debugger.md).

```
physx_PvdConnect
```

Closes the connection to the PhysX Visual Debugger. The PhysX Visual Debugger must already be open before you run this command. See [Debugger Configuration](physx-configuration-debugger.md).

```
physx_PvdDisconnect
```

For details, see [Using the Console Window](console-intro.md).

### Debugging with the ImGui Tool

Once you're in game mode, the immediate mode graphical user interface (**ImGui**) tool lets you adjust the PhysX debug settings.

**Note**
Reaching this tool requires the ImGui gem to be enabled. For details, see [Enabling Gems](gems-system-using-project-configurator.md).

**To debug with the ImGui tool**

1. Press **Ctrl+G** to drop into gameplay mode.

1. Press the **Home** key to bring up the **ImGui** tool. A **PhysX Debug** menu shows up beneath the **Perspective** viewport.

1. Click **PhysX Debug**.
**Example**
![[PhysX Debug menu in gameplay mode.]]

1. The changes available to you are as follows.
****
[[See the AWS documentation website for more details]]

### Debug Options in the PhysX Configuration

Debug settings can also be set within the **PhysX Configuration** tool. See [Debugger Configuration](physx-configuration-debugger.md).

## Anatomy of a Slice

### Anatomy of a Slice

In the diagram below, an example slice A holds references to two other slices, B and C, and keeps two instances of each:

![[Anatomy of an example slice]]

Every instance carries a data patch, which sits empty whenever no changes or overrides exist. Should slice A's instantiation of slice B differ from the source asset B, the data patch records exactly those differences. The next time slice A is instantiated, it brings along its slice B instances with those modifications already applied. Fields that were never overridden flow down through the hierarchy. Change a property value in the on-disk slice B asset, and the copy of B inside slice A picks up that change — provided the property for that instance wasn't already overridden in the instance's data patch.

Beyond holding references to other slices, a slice can carry any number of entities, from none upward. Such entities belong to that slice directly and don't come in by way of referenced slice instances. A slice isn't required to reference other slices at all. When a slice holds only its own original entities (the bottom box in the diagram) and references no other slices, it's known as a *leaf slice*.

Within a Lumberyard project, slice files carry the `".slice"` extension and are saved in an XML format.

### Anatomy of a Slice Data Patch

Whenever a slice references another slice and that reference gets overridden, the gap between the two is recorded in a data patch. Overrides range from the simple, like altering one field's value, to the more involved, like adding or removing whole components or entities. Exactly how the serialized data is laid out in a slice file comes down to which version of Lumberyard you're on.

### Readable XML Data Patch Format (v1.23+)

This data patch format makes component names, data types, and version details easy to spot. Seeing them no longer requires opening Lumberyard Editor. From the example below you can read off that:
+ The patch targets the `EditorCommentComponent`.
+ The component sits at version `1`.
+ An override is held on the `Configuration` field, carrying the value `"Test Override"`.
+ That field's type is `AZStd::string`.

```
<Class name="EditorCommentComponent" field="m_data" version="1" type="{5181117D-CD69-4C05-8804-C1FBE5F0C00F}">
    <Class name="EditorComponentBase" field="BaseClass1" version="1" type="{D5346BD4-7F20-444E-B370-327ACD03D4A0}">
        <Class name="AZ::Component" field="BaseClass1" type="{EDFCB2CF-F75D-43BE-B26B-F35821B29247}">
            <Class name="AZ::u64" field="Id" value="5131819312902549068" type="{D6597933-47CD-4FC8-B911-63F3E2B0993A}"/>
        </Class>
    </Class>
    <Class name="AZStd::string" field="Configuration" value="Test Override" type="{03AAAB3F-5C47-5A66-9EBC-D5FA4DB353C9}"/>
</Class>
```

**Note**
The Slice Upgrade Pipeline that arrived in Lumberyard v1.23 assists you in converting your slices over to this new format. For more on that upgrade tool and how to run it, see [Converting Slices with the Slice Upgrade Pipeline](component-slice-upgrade-process.md).

### Hexadecimal Data Patch Format (v1.22 and earlier)

The earlier data patch format serializes the data plus an address element from a binary stream, converting them into hexadecimal characters. Although this older version comes out shorter than the newer one, there's no way to tell by looking at it what data the patch actually holds.

```
<Class name="AddressType" field="value1" value="E564EC5000000000FFC1B4571E5634DCFDF548EE00000000F0F034C2DFE9535660EA016E00000000065EBCB500000000BF54BF3600000000" type="{90752F2D-CBD3-4EE9-9CDD-447E797C8408}"/>
<Class name="ByteStream" field="value2" value="00000000011C43DA906B7DEF4CA89790854106D3F983000000FF0000" type="{6F949CC5-24A4-4229-AC8B-C5E6C70E145E}"/>
```

## Working with Dynamic Slices

### Working with Dynamic Slices

For structuring the entity data in your worlds, slices are a potent tool. Within the editor you can cascade slices and break entity data down to whatever granularity you want, all while still gaining data sharing and inheritance across the whole hierarchy. A level-based game, for instance, builds each level as its own slice asset that holds instances of many other slices — and those slices can cascade many levels deep. You're free to spawn slices from other slices and pull in only the pieces you care about.

Plain slice assets (`.slice` files) depend on the editor and can't be instantiated at run time. Lumberyard does, however, offer a way to mark any `.slice` asset you've made as a *dynamic slice*. Mark a slice that way and the Asset Processor processes and optimizes it for you, emitting a `.dynamicslice` file asset. A dynamic slice is just the runtime form of its source slice, carrying runtime components only; the editor-only components get swapped for their runtime equivalents. On top of that, dynamic slices drop the data hierarchy entirely, since keeping it would inflate the memory footprint and slow down instantiation.

Returning to that level-based game example, you could mark your enormous level slice as a dynamic slice. Loading the level at game time then amounts to instantiating the `.dynamicslice` file that resulted.

You're free to produce dynamic slices at whatever granularity fits your game. Since slices load fully asynchronously, they make a strong fit for streaming approaches. A driving game, for example, might treat each city block as its own slice and load those slices predictively based on how the player is driving.

**To create a dynamic slice**

1. In the **Asset Browser**, right-click a `.slice` asset and pick **Set Dynamic Slice**.
![[Set the dynamic slice in the Asset Browser.]]

1. Asset Processor works through the source `.slice` file and turns out a `.dynamicslice` file. Back in the **Asset Browser**, that `.dynamicslice` file shows up as an asset of its own.
![[A newly created dynamic slice appears in the Asset Browser.]]

**To remove a dynamic slice**
+ In the **Asset Browser**, right-click the dynamic file and pick **Unset Dynamic Slice**.
![[Set the dynamic slice in the Asset Browser.]]

Asset Processor then removes the `.dynamicslice` file from the asset cache.

### Instantiating Dynamic Slices

The [Spawner](component-spawner.md) component is what you use to instantiate dynamic slices.

**To instantiate dynamic slices**

1. In the **Asset Browser**, select the `.dynamicslice` asset and drag it onto the **Slice** property of the **Spawner** component.

1. To have the dynamic slice instantiate the moment the level begins, select **Spawn On Activate**.

1. To instantiate the dynamic slice at some other moment, turn to scripting or C++. The Lua snippet below makes an EBus call instructing the **Spawner** component to instantiate its dynamic slice:

```
   SpawnerComponentRequestBus.Event.Spawn(self.entityId)
   ```

For more on working with slices, see [Working with Slices](component-slices.md).

### Additional Links
+ [ Amazon Lumberyard Getting Started series - Spawning dynamic slices (video)]
+ [ Spawning and Shooting a Projectile with Legacy Physics and Dynamic Slices with Lumberyard Script Canvas (video)]

## Dynamic Vegetation Concepts

### Dynamic Vegetation Concepts

These are the ideas the dynamic vegetation system is built around:
+ **What** – Choosing the kind of vegetation that shows up means having prebuilt vegetation assets on hand, such as `.cgf` or `.fbx` files. Lacking your own, you can fall back on Lumberyard's vegetation assets, which ship in the Starter Game project.
+ **Where** – Whether you want a little patch of flowers or a sprawling area filled with believable varieties of plants and objects, you have the means: use local area clusters in the foreground layer for the former and coverage areas in the background layers for the latter.

Vegetation filters let you write rules that pin down the surface angles, altitudes, distances from objects, and surface types on which vegetation grows.

Vegetation blockers carve out regions where vegetation won't appear. To keep a strip clear around a house, for example, place a vegetation blocker a bit larger than the building's footprint.
+ **How** – Coupling vegetation modifiers with a fitting gradient gives vegetation a random feel in its position, scale, rotation, and alignment to the slope. Gradients also tune how often each vegetation asset turns up when you draw on several assets for a single area.
+ **If** – Surface tag emitters let you tag particular surface types — roads, rivers, oceans, meshes, and so on. Reading those tags, the dynamic vegetation system identifies the surfaces and acts on rules you set up as inclusion and exclusion lists. To have water lilies show up on every water surface, for instance, add the water volume surface tag to the inclusion list. To keep them off roads, add the road surface tag to the exclusion list.

**Example**
In the image below, grass is kept off the river and road surfaces, while pebble clusters show up only on the roads.

![[Grass is excluded from the river and road surfaces, and pebble clusters appear only on road surfaces.]]

There are a few ways to tailor your vegetation:
+ Give your vegetation areas priorities. Priority decides the sequence in which the system populates the areas.
+ Lean on adjustable gradients like the **Perlin Noise Gradient** to echo the kinds of vegetation clusters you tend to see in nature.
+ Store your tailored vegetation areas as slices, which lets you reuse them across other levels or hand them off to collaborators. Slice overrides then let you make minor or major tweaks to individual instances of the slice.

### Dynamic Vegetation Components

A typical workflow for building a fresh vegetation area begins by creating an entity and giving it a **Vegetation Layer Spawner** component. You then add the two required components to that entity, which set the area's shape and the assets it displays. After that, you can layer on optional components such as vegetation filters and modifiers.

Any further components that adjust the vegetation area — gradients, blockers, blenders — have to live on separate entities. Those separate entities can be siblings or children of the entity that holds the **Vegetation Layer Spawner** component.

The table below outlines what the dynamic vegetation components do along with the components they usually work alongside. The most frequently used components sit at the top. Where components are grouped into a category, such as vegetation filters, they're cited by that category rather than listed one by one. The optional and incompatible columns don't cover every component in each category, only the ones tied to dynamic vegetation.

****

| Primary Component Attached to an Entity | Description | Required Components | Optional Components | Incompatible Components |
| --- | --- | --- | --- | --- |
| Vegetation Layer Spawner | Primary component for creating a vegetation area. Determines layer priority and filter stage. | [[See the AWS documentation website for more details]] | [[See the AWS documentation website for more details]] | [[See the AWS documentation website for more details]] |
| Gradients category (only one per entity) | Creates a gradient that other components such as the **Vegetation Distribution Filter** and the **Vegetation Asset Weight Selector** can reference. Provides a gradient that the referencing components use to distribute vegetation or other environmental ornaments. Gradient types include Perlin noise, white noise, image, and so on. | Some components in this category require another component. For example: [[See the AWS documentation website for more details]] | You can add certain Gradient Modifier components alongside the Gradient component. | Certain Gradient Modifier components are incompatible. For a better workflow, add Gradient Modifier components to a separate entity and then reference the Gradient entity ID. |
| Gradient Modifiers category (only one per entity) | Modifies a gradient. Reference the Gradient entity ID in the Gradient Modifiers component's properties. | Some components in this category require another component. For example: [[See the AWS documentation website for more details]] | None | [[See the AWS documentation website for more details]] |

## Dynamic vegetation

### Dynamic vegetation

The dynamic vegetation system relies on vegetation components to shape vegetation coverage for worlds of any scale. Putting the system to use requires enabling the **Vegetation** gem for your game project.

For details, see [Enabling Gems](gems-system-using-project-configurator.md).

![[Example of vegetation landscape that you can achieve by using dynamic vegetation.]]

By mixing components from the vegetation category with those from others, you can do the following:
+ Build up layers of background vegetation and stake out local vegetation areas around environmental objects and points of interest like buildings.
+ Lay down vegetation through live WYSIWYG (what you see is what you get) vegetation authoring.
+ Rework any facet of vegetation at any stage of development without starting over. Every edit is nondestructive and spreads quickly across the level.
+ Construct rich ecological biomes within a single nested slice that holds many layers of broad coverage for blending across regions or a whole world.
+ Set vegetation to take root only on certain surfaces. Components let you dictate where vegetation may grow, such as across a band of ground slope angles or at particular altitudes.

In several respects the dynamic vegetation system works together with the [static vegetation system](vegetation-intro.md). A couple of examples:
+ The same assets serve both the dynamic and the static vegetation systems
+ Static vegetation can be set up to block out dynamic vegetation

Here is how dynamic vegetation diverges from static vegetation.

****

|  | Dynamic Vegetation | Static Vegetation |
| --- | --- | --- |
| World size | Limited only by Lumberyard maximum world size | Maximum of 2K–4K |
| Templates | Slices | Not templatable |
| Saved as | Procedural mechanisms | Static placement data |
| Generated | In-game just-in-time placement | As level data |

Components from other categories let you take dynamic vegetation further still. To unlock everything the dynamic vegetation system can do, enable the gems below.

**Vegetation gem (required)**
Supplies the dynamic vegetation system together with the core vegetation components. They form the basis for building areas and registering those areas with the system.

**Gradient Signal gem (dependency)**
Supplies the gradient and gradient modifier components that are central to the procedure-driven approach behind dynamic vegetation. The gradient components emit assorted gradient signals, including random noise and Perlin noise. The gradient modifier components then adjust and blend those gradient signals.
Feeding gradient signals into modifier components (positional jitter, for one) or filter components (vegetation distribution, for one) yields believably random expressions of vegetation across the game world.

**Surface Data gem (dependency)**
Lets surfaces such as terrain or meshes give off signals, or tags, that announce their surface type. A vegetation surface mask filter then lets you either allow vegetation onto a particular surface via an inclusion list or keep it off via an exclusion list. Those same tags can also be recaptured as a gradient signal through the **Surface Mask Gradient** component.

**FastNoise gem (optional)**
Supplies an expressive **FastNoise Gradient** component capable of generating a wide range of procedural noise variations. Within the Lumberyard **Entity Inspector**, the **FastNoise Gradient** component shows up under the **Gradient** category. You work with it the same way as any other gradient component.

**Topics**
+ [Dynamic Vegetation Concepts](dynamic-vegetation-concepts.md)
+ [Dynamic Vegetation Procedures](dynamic-vegetation-procedures.md)

## Dynamic Vegetation Procedures

### Dynamic Vegetation Procedures

Crafting convincing dynamic vegetation in Lumberyard begins with a handful of basic procedures, which you can then extend with limitless customization.

You can run through these procedures in the order shown, which lays out a basic workflow, or simply cherry-pick the ones you need. The examples throughout these procedures draw on assets from the Starter Game project.

The table below sums up each documented procedure, what it's for, and which components it uses.

****

| Procedure | Purpose | Components Used |
| --- | --- | --- |
| [Creating a Vegetation Layer](dynamic-vegetation-procedures-create-vegetation-layer.md) | The first basic step in creating dynamic vegetation. Establishes the size and shape of your vegetation area and adds vegetation assets. | Vegetation Layer Spawner, a Shape component, and Vegetation Asset List |
| [Using Gradients to Create Random Distribution](dynamic-vegetation-procedures-gradient-random-selection.md) | Gradients can create a random, natural look in the selection and placement of your vegetation. You add a Gradient component to a separate entity and reference it from the Vegetation Layer Spawner entity. | On the **Gradient** entity: **Perlin Noise Gradient** and **Gradient Transform Modifier** On the **Vegetation Layer Spawner** entity: **Vegetation Asset Weight Selector** and **Vegetation Distribution Filter** |
| [Adding Scale, Rotation, and Position Modifiers](dynamic-vegetation-procedures-adding-modifiers.md) | Changes the look of your vegetation even more by adding scale, rotational, and positional variances. Uses the gradient that you created in the previous procedure. | Vegetation Rotation Modifier, Vegetation Scale Modifier, and Vegetation Position Modifier |
| [Saving the Vegetation Area as a Slice](dynamic-vegetation-procedures-saving-slice.md) | Save your vegetation as a slice so that you can place instances of it in multiple areas of your level. |  |
| [Expanding Vegetation Coverage](dynamic-vegetation-procedures-coverage.md) | Expand your vegetation coverage to use in another area or to cover your entire level. | **Vegetation Reference Shape** or **Shape** component |
| [Blocking Vegetation in Select Areas](dynamic-vegetation-procedures-vegetation-blockers.md) | Create a vegetation blocker to prevent vegetation from appearing in a specific area of your level. | **Vegetation Layer Blocker** and a **Shape** component |
