# Asset Browser, Asset Memory Analyzer Gem

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Asset Browser; Asset Memory Analyzer Gem.

## Asset Browser

### Asset Browser

By presenting every project asset in a source folder-and-file layout, the **Asset Browser** gives you fast access to and interaction with your content. Pairing the **Asset Browser** with other editor pieces — the viewport and the **Entity Inspector**, for example — can smooth out your development workflow.

Everything in the watch folders listed in your `lumberyard_version\dev\AssetProcessorPlatformConfig.ini` file shows up in the **Asset Browser**. Files you can use are drawn in white there, while files you can't — `.exe` or `.zip`, say — show up gray.

**To open the Asset Browser**

1. In Lumberyard Editor, open **Tools**, then **Asset Browser**.
![[Search and view assets in your game project with the Asset Browser.]]

1. Position the **Asset Browser** window wherever it suits you in Lumberyard Editor.

Source assets appear in the **Asset Browser** alongside the products they generate — an `.fbx` file, for instance, lists its meshes and animations. That said, when a source and its product carry the same name and extension, the products stay hidden to conserve space.

**Example**
Two products come from the `WombearActor.fbx` file: an actor and a mesh.

![[A WombearActor.fbx source file with two products.]]

Anything that hasn't been processed or that Lumberyard Editor can't use is shown gray.

![[Ignored or unprocessed files are grayed out in the Asset Browser.]]

The **Asset Browser** supports the following actions:

**Contents**
+ [Drag and Drop](#asset-browser-intro-drag-drop)
+ [Context Menu Operations](#asset-browser-intro-right-click-context)
+ [Finding a Slice in the Asset Browser from the Viewport](#asset-browser-intro-viewport)
+ [Filtering](#asset-browser-intro-filtering)

### Drag and Drop

Assets can be dragged out of the **Asset Browser** and dropped into either the viewport or the **Entity Inspector**.

Dropping an asset from the **Asset Browser** onto the viewport prompts Lumberyard Editor to:
+ Spawn a fresh entity at wherever the cursor sits.
+ Attach the matching component — the one whose icon sits beside the asset in the **Asset Browser**.
+ Wire the asset into that component's property.

**Example**
Drag the `brokenrobot05.cgf` file onto the viewport and you get a new entity, a **[Mesh](component-static-mesh.md)** component, and the asset bound to the **Mesh asset** property over in the **Entity Inspector**.

![[Dragging an asset from the Asset Browser into the viewport automatically creates an entity and assigns a Mesh asset.]]

**Example**
In the **Entity Outliner** you can highlight several entities at once, then drag an asset into the **Entity Inspector**. Doing so attaches the **Mesh** component plus the matching mesh asset to all the selected entities.

![[Animation showing a boulder mesh asset dragged into the Entity Inspector while three empty entities are selected in the Entity Outliner. Three boulders appear in the viewport.]]

Dragging a file of the right type straight into a component property's field is also supported.

**Example**
Drop an asset file (`.cfg`) onto the **Material asset** field of the **Mesh** component, and the boulder in the viewport takes on the new asset.

![[Animation showing a material dragged from the Asset Browser into the Entity Inspector. The material is dropped onto the Mesh component's Material override field.]]

### Context Menu Operations

Right-clicking any asset in the **Asset Browser** brings up a context menu. You'll see these entries:
+ **Open with associated application** – Launches the file in whatever default application you've designated. If you set Photoshop for `.tiff` files, for example, the file opens there.
+ **Open in Explorer** – Brings the asset up in Windows Explorer.
+ **Copy Name To Clipboard** – Puts the asset's name on the clipboard.
+ **Copy Path To Clipboard** – Puts the asset's path on the clipboard.
+ **Edit Texture Settings** – Loads the asset into the Texture Settings Editor. See [Texture Settings Editor](texture-settings-editor.md) for more.

**Note**
Certain files can also be opened in the Lumberyard tool that suits them — `.lua` files in the **Lua Editor**, for instance.

![[Right-click context menu for assets in the Asset Browser]]

**FBX Files**
A handful of files — `.fbx` files among them — carry an extra **Edit Settings** entry that brings up the **FBX Settings** tool. See [Customize FBX asset export with FBX Settings](fbx-intro.md) for more.

![[Right-click context menu for an .fbx file in the Asset Browser.]]

**Slices**
Slices come with these extra entries:
+ **Set Dynamic Slice** – Produce a runtime form of a slice. See [Working with Dynamic Slices](dynamic-slices-what-is.md) for more.
+ **Unset Dynamic Slice** – Take away a dynamic slice.
+ **Open in Slice Relationship View** – Lay out the slice's dependencies and dependent members in a tree.
**Example**

Pictured below is the **Slice Relationship View** for the Starter Game's **Maze_Decor_Interior** slice. See [Working with Slices](component-slices.md) for more.
![[Slice Relationship View dialog box.]]

**Source Control**
With source control turned on, these extra entries show up:
+ **Check Out** – Check the file out of source control.
+ **Undo Check Out** – Reverse a check out on the file.
+ **Get Latest Version** – Pull down the newest version of the file.
+ **Add To Source Control** – Place the file under source control.
![[Right-click context menu in the Asset Browser with source control enabled.]]

### Finding a Slice in the Asset Browser from the Viewport

Inside the viewport, right-click a slice or slice entity and pick **Find slice in Asset Browser**. The **Asset Browser** then jumps to the matching slice.

![[Right-click the context menu in the viewport to locate a slice in the Asset Browser .]]

### Filtering

What shows up in the **Asset Browser** can be narrowed by file name, by asset type, or by both together.

**To filter your assets**

1. Click the filter icon at the top right of the **Asset Browser**.

1. Tick one or more asset types.
![[Filter assets by type in the Asset Browser.]]

1. For a file-name filter, type your search terms into the search bar.

The filter runs dynamically, so the results refresh while you type.
![[Type search terms into the Asset Browser's search bar.]]

1. To clear what you've picked, open the **Filter by** drop-down menu and click **Reset** or **Clear**.

Search also brings these behaviors:
+ Handles several words at once, running an `and` search across assets and directories that hold every term in any order.
+ Ignores letter case.
+ Surfaces product assets matching the search string.
+ Surfaces source assets that both match the search string and have at least one valid product.
+ Surfaces directories that match the search string and hold at least one valid product. For each directory shown, every product within it and its subdirectories is shown too.

## Asset Memory Analyzer Gem

### Asset Memory Analyzer Gem

Keeping resources under control is critical, above all on platforms such as mobile devices and consoles, where both heap (system memory) and video memory (VRAM) run scarce. Across any given project, the bulk of the memory it gets to run with goes to the asset files that make it up — models, textures, animations, and audio. **Asset Memory Analyzer** reveals how memory gets spread across your assets while the project runs. For balancing memory use and wringing the best performance out of a project, it's a tool you won't want to be without.

The **Asset Memory Analyzer** is an Amazon Lumberyard Gem that lays out a per-asset table of heap and VRAM allocations by way of the **ImGUI** (Immediate Mode Graphical User Interface) overlay. On top of showing live allocations for the assets loaded in the project, the **Asset Memory Analyzer** can write allocation data out to `JSON` and `CSV` files.
+ [Enable the **Asset Memory Analyzer**](#enable-asset-memory-analyzer)
+ [View Live Asset Memory Analysis with **ImGUI**](#view-live-asset-memory-analysis)
+ [Export an Asset Memory Analysis Snapshot to a File](#export-asset-memory-analysis-to-file)
+ [View a JSON Asset Memory Analysis Snapshot in a Browser](#view-json-snapshot-in-browser)
+ [Instrumenting Code for Asset Memory Analysis](#instrumenting-code)

### Enable the **Asset Memory Analyzer**

Putting the **Asset Memory Analyzer** to work means switching on asset scope tracking, configuring and compiling a **profile** build of your project, and turning on asset memory analysis.

1. Through Project Configurator, add the **Asset Memory Analyzer** Gem and ImGUI Gem to your project.

1. Switch on asset scope tracking by uncommenting the `enable_memory_tracking` line and setting it to `True` in the `user_settings.options` file found under `\dev\_WAF_\`.

```
   ...
   ;use_crcfix = True
   enable_memory_tracking = True
   ;generate_sig_debug_output = False
   ...
   ```

1. Configure your project.

**lmbr_waf configure**

1. Build a **profile** build of your project.

**lmbr_waf build_*win_x64_vs2019*_profile -p all --progress**

1. Enable asset memory analysis by setting the CVAR `assetmem_enabled=1` from the Editor Console. To keep the setting around, add `assetmem_enabled=1` to a fitting config file such as `/dev/system_windows_pc.cfg`.

### View Live Asset Memory Analysis with **ImGUI**

For a live look at asset memory allocation, turn on the **ImGUI** overlay during gameplay and pick **Asset Memory Analyzer** in the **ImGUI** window.

1. In the Lumberyard Editor, hit Ctrl+G or click the **Play** button to run your project.

1. Press the Home key to bring up the ImGUI overlay window.

1. From the top of the **ImGUI** overlay window, choose **Asset Memory Analyzer**.

Every recorded asset shows up alongside its allocation count and total size in kilobytes, split between heap and VRAM. The controls running along the top of the **ImGUI** overlay window let you sort the table by heap size, heap count, VRAM size, VRAM count, or alphabetically by asset label.

**Note**
An asset's label is its full path starting from the root of the project folder.

Click the **arrow** to an asset's left to unfold it and see the individual allocations and references that asset holds.

### Export an Asset Memory Analysis Snapshot to a File

A snapshot of asset memory allocation can be written out to a `JSON` or `CSV` file in three ways:
+ Click **Asset Memory Analyzer** in the **ImGUI** overlay window and pick **Export JSON** or **Export CSV**.
+ Run the console commands **assetmem_export_json** or **assetmem_export_csv** from the Editor Console to produce the file.
+ From C++, call `ExportJSONFile` or `ExportCSVFile` on the `AssetMemoryAnalyzerRequestBus`, passing `nullptr`, to write the file to its default spot.

```
  EBUS_EVENT(AssetMemoryAnalyzerRequestBus, ExportJSONFile, nullptr);
  ```

The snapshot file lands in the project log directory at `dev/Cache/ProjectName/pc/user/log`, named something like `assetmem-2020-01-30-11-45-25.json` or `.csv`.

**Note**
Given what the `CSV` format can carry, only a top-level overview of assets makes it into `CSV` — *minus* the nested drill-down you get from the `JSON` file or the **ImGUI** overlay window.

### View a JSON Asset Memory Analysis Snapshot in a Browser

A web viewer bundled with Lumberyard lets you open `JSON` snapshots in a browser. You'll find it at `\dev\Gems\``AssetMemoryAnalyzer/www/AssetMemoryViewer/index.html`. Open `index.html`, then either drag-and-drop the `JSON` file onto the page or click the target area to browse for it. The file's contents then turn up in an expandable table.

**Note**
Chromium based browsers are most reliable.

Any column can serve as the table's sort key. The columns break the data down along several axes:
+ **Heap** allocations and **VRAM** allocations
+ **Local** summary not including any sub-assets and **Total** summary including all sub-assets
+ **Number** of allocations and **Kilobytes** allocated

Expand an asset and you'll get its individual allocations plus the sub-assets pulled in through references.

The fields atop the table let you narrow the assets by their label across a range of conditions, regular expressions among them.

### Instrumenting Code for Asset Memory Analysis

**Initial Loading of an Asset**
The **Asset Memory Analyzer** traps heap and VRAM allocations that occur over a slice of executing code, or scope, while an asset is flagged for recording. As a system begins loading a new asset, it should wrap the C++ scope where that asset may be allocating in the `AZ_ASSET_NAMED_SCOPE` macro. For instance:

```
#include <AzCore/Debug/AssetMemoryDriller.h>

Foo* LoadMyFooAsset(const char* name)
{
    AZ_ASSET_NAMED_SCOPE("Foo: %s", name);
    Foo* result = aznew Foo(name);  // The call to aznew will be recorded as associated with the asset "Foo: <name>"

return result;  // Once we exit this function, the asset will no longer be in scope, and subsequent allocations will not be recorded
}
```

**Subsequent Processing of an Asset**
Later, when the asset is being updated, otherwise worked on, or handed across to a different thread, reach for the `AZ_ASSET_ATTACH_TO_SCOPE` macro together with a pointer the initial asset both allocated and tracked. From there, any further allocations stay tied to that same asset until the declaration's scope closes.

```
#include <AzCore/Debug/AssetMemoryDriller.h>

void UpdateAllFoos(const AZStd::vector<Foo*>& allFoos)
{
    for (Foo* foo : allFoos)
    {
        AZ_ASSET_ATTACH_TO_SCOPE(foo);  // Subsequent allocations in this scope will associate with any asset that was in scope when foo was allocated
        UpdateFoo(foo);
    }
}

void UpdateFoo(Foo* foo)
{
    aznew Bar;  // This automatically gets recorded with the owning asset for foo
    AZStd::thread doThreadedWork([foo]()
    {
        // Work being done on a different thread means we need to reattach to the owning asset
        AZ_ASSET_ATTACH_TO_SCOPE(foo);
        aznew Bar;  // This will now be recorded under the owning asset for foo
    });
    doThreadedWork.join();
}
```

You can attempt to attach to any pointer born while that asset held scope, *or even any slice of memory that was allocated to it*.

As an example, the code below is valid:

```
#include <AzCore/Debug/AssetMemoryDriller.h>

struct Baz
{
    int a;
    char* b;
    double c;
};

Baz* CreateBaz(const char* name)
{
    AZ_ASSET_NAMED_SCOPE(name);
    Baz* baz = aznew Baz;  // bar is associated with the named asset
    return baz;
}

void TestScopes()
{
    Baz* baz = CreateBaz("My test baz");

{
        AZ_ASSET_ATTACH_TO_SCOPE(&baz->c);  // This works, even though "c" didn't have its own allocation
        baz->b = aznew char[32];  // This allocation will be recorded under the asset "My test baz"
    }
}
```

Attaching to an object allocated within a scope doesn't require holding its original pointer. That opens the door to attaching, across systems, to objects defined with multiple inheritance.

**EBus Processing of and Asset**
For every handler that receives an event, EBus handlers can automatically try to attach to a scope. This holds when the handler itself was allocated as part of an asset.

When the handler came into being while an asset was in scope, you can tweak an EBus like so:

```
#include <AzCore/Debug/AssetMemoryDriller.h>

class MyEvents : public AZ::EBusTraits
{
    // Process individual events by first attempting to attach to the asset that owns the handler
    template<typename Bus>
    using EventProcessingPolicy = Debug::AssetTrackingEventProcessingPolicy<Bus>;

// Regular Ebus definitions
    virtual void MyFunction() = 0;
};
```

A handful of Lumberyard EBuses already rely on this, the **TickBus** among them. Spot others that ought to, and please add them! Don't reach for this `EventProcessingPolicy` by default where it doesn't fit.

Keep in mind that instrumentation carries some overhead, and that overhead can drag your project's performance down.

Standing up a fresh named scope calls for:
+ function calls
+ an environment lookup
+ locking a mutex
+ two hashtable lookups
+ thread-local modificationss

Attaching to a scope that already exists calls for:
+ function calls
+ an environment lookup
+ locking a mutex
+ a lookup in a large red-black tree
+ thread-local modificationss

Most often the cost is fairly small, yet it's large enough that you shouldn't scatter the `AZ_ASSET_ATTACH_TO_SCOPE` macro about or slap the `AssetTrackingEventProcessingPolicy` onto your EBus without cause — above all when there's little chance of attaching to anything.

With asset tracking switched off — that is, while the `AZ_ANALYZE_ASSET_MEMORY` macro stays undefined — instrumenting scopes costs nothing whatsoever. That's the default in **performance** builds.

**Note**
In **debug** builds alone, EBuses using the `AssetTrackingEventProcessingPolicy` still pay a function-call indirection per handler attached to the bus. Outside debug builds, that call gets inlined away.
