# Asset Processor Interface, Compiling Shaders For Release Builds, Shader Compiler Proxy, Using Image Naming Conventions ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Asset Processor Interface; Compiling Shaders for Release Builds; Shader Compiler Proxy; Using Image Naming Conventions; Working with assets in Lumberyard; Track View Editor Nodes; Using Multiple Skin Attachments for an Actor; Blast Family component.

## Asset Processor Interface

### Asset Processor Interface

The Asset Processor interface lays out several areas packed with detail about the assets it processes. The example below points them out.

A – Processing status
Shows where asset processing stands along with the project name, its root location, and the processor port.

B – Tabs
Offers narrowed views into the Asset Processor's features. The sections that follow cover the tabs one by one.

C – Asset Status
Lays out the asset's status and source-asset details inside a sortable table.

D – Asset status search with filter
Narrows your search by keyword, by regular expression, or by status.

E – Event log details
Surfaces extra detail tied to whichever row you've picked in the asset status table.

F – Event log details filter
Pares the view down to warnings and errors.

G – Context details
Once switched on, exposes targeted debugging detail for the asset. It starts out turned off.

H – Event log line details table
Shows the debugging values the program set for the line you've selected in the **Event log details**, all emitted as processing runs.

I – Asset processing timer
After processing finishes, it lays out the time spent on scans, on analyzing assets, and on producing the build.

### Jobs

The **Jobs** tab surfaces the current state of asset processor jobs, including where jobs stand, what events came up while processing, and the asset processor's detailed log output.

### Asset Status

The **Asset Status** table shows the state of the assets Lumberyard is processing. Pick a row to bring up that asset's processing context in the **Event Log Details** table.

Each column in the **Asset Status** table reports one of these details about an asset:
+ **Source** – Asset's file name and location
+ **Completed** – Timestamp of the process completion
+ **Platform** – Game platform
+ **Job Key** – Specific job process

#### Status Column

The **Status** column lets you sort by status type.

The column headers convey this about each asset:
+ **Completed ** – Fully handled and turned into game-usable form
+ **Failed** – Did not succeed and calls for investigation and debugging
+ **In Process** – Underway now; it will switch to **Completed** or **Failed** once done
+ **Pending** – Still in line for processing

#### Filtering by Keyword and Status

Type keywords and regular expressions into the filter box to narrow the table view. Those regular expressions are ordinary `std::regex` in extended format, and the usual `std::regex` rules apply.

**Example**
A regex that matches every file whose name ends in `.png`:

```
*.png
```
Here the asterisk (*) stands for any character, repeated zero or more times.

**Example**
A regex that picks up any file living under a `Slices` subdirectory:

```
/Slices/.+
```
Here the dot-plus (.+) stands for any character, repeated one or more times.

To view all assets with a particular status, do one of the following:
+ Type the status keyword (for example, "failed").
+ Click the filter icon and select the status types that you want to see.

Whatever filters you set stay on until you take them off. Clear the status type box, or click the X beside the filter's label.

#### Using a Row's Context Menu

Each row in the **Asset Status** table supports actions of its own. Right-click a row to bring up a context menu offering these actions:

**Show in Asset Browser**
Spotlights the asset over in the Editor's Asset Browser, which requires the Editor to be open and running.

**Open in Explorer**
Brings the asset up in Windows Explorer.

**Copy**
Puts the asset's name on the clipboard.

**Open log file**
Brings up the latest log file for the asset, when there is one. Bear in mind that straight file copies and other lightweight processing steps leave no log behind.

**Open folder with log file**
Opens the folder that holds the asset's log file.

### Event Log Details

The **Event Log Details** table lets you inspect processing information for whichever asset you pick in the **Asset Status** table. It serves as an activity log, charting how the asset was handled along with any errors or warnings raised during processing.

Icons in the **Status** column flag these kinds of message:

**Information**
Extra supporting notes about how the asset was processed are on hand.

**Warning**
Check the **Message** column for details on a possible snag in processing this asset.

**Error**
Where the asset sits plus the precise error thrown while trying to process it.

The **Source** column points to the subsystem that produced the message (**AssetBuilder**, say) or to a catch-all type such as **Warning** or **Error**.

The **Message** column carries the details about how the selected asset was processed.

**Note**
Now and then the **Message** column tags **Errors** with **E:** and warnings with **W:**.

A context menu on the **Event Log Details** table also handles copy actions. You can copy any of the following to the clipboard:
+ **Copy Line** – The log line you've highlighted
+ **Copy Line With Details** – The highlighted line plus whatever related entries show in the **Event log line details** table
+ **Copy All** – Every log line, together with each item's tucked-away details

#### Event Log Line Details

The **Event Log Line Details** table appears once you turn on the **Context Details** option. It carries any extra information about the line you've selected in the **Event Log Details** table. These details tend to matter only when you're tracking down a problem with a specific asset.

A context menu on the **Event Log Line Details** table handles copy actions too. These go to the clipboard:
+ **Copy Selected Key** – Whatever text sits in the **Key** column of the highlighted row
+ **Copy Selected Value** – Whatever text sits in the **Value** column of the highlighted row
+ **Copy All Values** – Every key and value in the table

### Assets

The **Assets** tab spreads out information about the assets belonging to your active project, the asset's name, the files the resource compiler turns out, and dependencies among them. On top of source assets, you can browse the generated assets too and chase down any missing dependencies.

### Source assets

Open the **Source Assets** view of the **Assets** tab and it shows the assets gathered during processing, letting you explore their dependencies, products, and related jobs, and force a rebuild when you need one.

A – Search bar
Hunt for assets here. This search bar shows up in the Source Assets view as well as the Product Assets one. It matches partial file names and accepts regular expressions, behaving identically across the **Source Assets** and **Product Assets** views.

B – Source asset list
Every source asset matching the active search filter. With the search blank, it lists all the source assets the project draws on.

C – Asset information
The fine-grained detail for whichever asset is currently picked in the list, including its name, the folder holding it on disk, and the GUID the Lumberyard asset system assigns it.

D – Products
The compiled products built out of the source asset. Click the popout icon beside a product name to jump straight to that asset in the **Product Assets** view.

E – Outgoing source dependencies
Every source asset that needs an output from this one before it can process. See [Why define product dependencies?](asset-bundler-overview.md#why-use-product-dependencies) for more information on product dependencies.

F – Incoming source dependencies
Every source asset whose jobs have to finish before this asset can be processed. See [Why define product dependencies?](asset-bundler-overview.md#why-use-product-dependencies) for more information on product dependencies.

### Product assets

A – Product asset list
Every product asset matching the active search filter. With the search blank, it lists all the products on hand.

B – Asset information
The detail for the product asset, covering its GUID, when the product was last built, the job type behind it, the platform it was produced for, and the source asset that served as its main input.

C – Outgoing product dependencies
Every product asset that hinges on this one. For your project to run and ship correctly, all of them have to land in the final bundle. See [Why define product dependencies?](asset-bundler-overview.md#why-use-product-dependencies) for more information on product dependencies.

D – Outgoing unmet path product dependencies
The product assets this one leans on that are hardcoded paths the Lumberyard runtime loads. Since the asset processor doesn't always generate these products, they get filed under their own dependency category. See [Hardcoded File Loads](asset-bundler-assets-resolving.md#asset-bundler-assets-resolving-hardcoded-file-loads) for information on resolving path product dependency issues.

E – Incoming product dependencies
The product assets that this product leans on. For your project to run and be distributed correctly, every one of them has to be in the final bundle. See [Why define product dependencies?](asset-bundler-overview.md#why-use-product-dependencies) for more information on product dependencies.

F – Missing dependency scanner
Run the missing dependency scanner from inside the Asset Processor. See [Using the Missing Dependency Scanner](asset-bundler-missing-dependency-scanner.md) for more information.

### Logs

The **Logs** tab reports events from the Asset Processor's own internal workings rather than logs for processing any individual asset. What's here comes in handy when you need to troubleshoot the Asset Processor itself.

Right-click to access the **Logs** context menu.

### Shaders

The **Shaders** tab shows a table of information about shader compiler proxies, and shader failures turn up here. For more information, see [Shader Compiler Proxy](asset-pipeline-shader-compiler.md).

### Connections

The **Connections** tab lists the devices and programs the Asset Processor is connected to along with their platform. Approved connections go in the **White Listed Connections** box and rejected ones in **Rejected Connections**.

Under the **Enabled** column of the **Active Connections** table, automatic connections read **Auto**, meaning the Asset Processor set them up itself; Asset Builder connections are one example. Connections you create yourself instead show a check box. Tick it and the Asset Processor will keep trying to reconnect to them. These custom connections suit special cases, like reaching mobile devices outside a company's internal network.

A connection you made yourself can be edited or removed, and you can add new ones as well.

### Tools

The **Tools** tab is where you steer how your assets get scanned. Reach for **Faster Scanning Mode** when a full asset scan isn't needed. For more information, see [Enabling Asset Processor's Faster Scanning Mode](asset-processor-faster-scanning.md).

## Compiling Shaders for Release Builds

### Compiling Shaders for Release Builds

When you build game projects in Lumberyard, the shaders for release builds ought to be compiled and packed into `.pak` files.

**Mobile devices** – Mobile devices don't support runtime shader compilation in release builds. Shaders compile at run time only when you're in profile or debug mode and can reach a [remote shader compiler server](mat-shaders-custom-dev-remote-compiler.md). For more information, see the following:
+ [Connect to the Shader Compiler](android-build-deploy.md#running-the-shader-compiler-for-android)
+ [Creating a Release App](ios-creating-release-app.md)
+ [Running the Shader Compiler on Amazon EC2](ios-android-running-shader-compiler-amazon-EC2.md)

**macOS** – On macOS, the shader compilation pipeline leans on the High-Level Shader Language (HLSL) optimizer. During development, running a game on macOS means hooking up to a shader compiler hosted on either your PC or a macOS box. That compiles, on demand, the slice of shaders your game needs. For more information, see [Building Shaders for macOS Games](osx-shaders-building.md).

**Windows DirectX** – On Windows builds using the DirectX module, runtime shader compilation does work for release builds. Even so, compiling shaders into `.pak` files is strongly advised for performance, since compiling at run time can introduce unwanted frame-rate swings. On top of that, objects relying on run-time-compiled shaders may stay invisible until those shaders finish compiling.

Release builds call for these shader `.pak` files:
+ `Shaders.pak` – Needed only when you intend to support runtime compilation. The source shaders sit in the `lumberyard_version\dev\Engine\Shaders\` directory.
+ `ShaderCache.pak` – Every combination of compiled shaders that Lumberyard draws on.
+ `ShaderCacheStartup.pak` – The compiled shaders consumed during startup.

### Generating Shader .pak Files

To produce shader `.pak` files, reach for these tools:
+ **Shader Compiler** – The shader compiler server produces the `ShaderList.txt` file holding every shader your game uses. This server runs either locally or on a remote PC.

For more information, see [Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md).
+ **`ShaderCacheGen.exe`** – File that fills the local shader cache folder with all the shaders named in the `ShaderList.txt` file.

For more information, see [ShaderCache.pak File Generation](mat-shaders-custom-dev-cache-intro.md#mat-shaders-custom-dev-cache-generation).
+ **`lmbr_pak_shaders.bat`** – Batch file that generates the `ShaderCache.pak` files.

For more information, see [ShaderCache.pak File Generation](mat-shaders-custom-dev-cache-intro.md#mat-shaders-custom-dev-cache-generation).

## Shader Compiler Proxy

### Shader Compiler Proxy

Certain mobile devices reach the network only over a USB TCP/IP tunnel and may have no direct route to a shader compiler server. Lumberyard's shader compiler proxy component lets such devices relay their shader compiler requests across the Asset Processor connection.

This proxy link is good only for reaching the shader compiler server on that protocol; it isn't a general-purpose network bridge or tunnel. To put the shader compiler proxy to work, open the `system_assetsplatform.cfg` file and adjust these values:
+ `r_ShaderCompilerServer = IP address of shader compiler server` – Points to the shader compiler server as seen from the machine running `AssetProcessor.exe`. For instance, **localhost** works when the Asset Processor and the shader compiler server share one computer.
+ `r_ShadersRemoteCompiler = 1` – Compiles shaders remotely.
+ `r_AssetProcessorShaderCompiler = 1` – Sends the shader compiler through the Asset Processor. Leave it off (not 1) and the device tries to connect straight to the shader compiler server at the IP you set.

## Using Image Naming Conventions

### Using Image Naming Conventions

Any [image processing preset](asset-pipeline-creating-image-processing-presets.md), stock or homemade, is fair game. Just tack its suffix onto the end of the file name before you drop the file into your Lumberyard directory.

**Example**
Building an image you mean to use as a decal? Append the `_decal` suffix to the file name ahead of the extension. To turn `scorchmark.tif` into a decal, for instance, rename it `scorchmark_decal.tif`. Drop it into your Lumberyard directory afterward and Asset Processor handles it automatically.

Plenty of presets already ship with the engine. For the full roster, check the `rc.ini` file in the `lumberyard_version\dev\Bin64vc141\rc` directory.

A handful of the existing presets are:
+ `_diff` – Albedo
+ `_spec`, `_refl` – Specular textures
+ `_ddn` – Normal map texture
+ `_ddna` – Normal map texture with smoothness in alpha
+ `_bump` – Converts grayscale texture to normal map
+ `_displ` – Displacement map
+ `_decal` – Decal
+ `_detail` – Merged detail maps
+ `_cm`, `_cubemap` – HDR reflection textures
+ `_cch` – Color chart
+ `_mask` – Grayscale mask
+ `_sss`, `_trans`, `_opac` – Opacity

## Working with assets in Lumberyard

### Working with assets in Lumberyard

### Working with assets in Lumberyard

Get to know how to manage, process, and package the assets behind your Lumberyard game. This documentation walks through the Lumberyard Asset Browser tool, the asset pipeline, organizing and managing game assets, and bundling them for delivery.

**In this section:**

| Topic Area | Description |
| --- | --- |
| [Asset Pipeline](asset-pipeline-intro.md) | Get acquainted with the Lumberyard asset pipeline and its asset builders, which take raw art, shaders, and the rest and convert them into game-ready formats you can import directly into the Lumberyard editor. |
| [Asset Processor](asset-pipeline-processor.md) | Learn how the Lumberyard Asset Processor tool keeps track of and stores the dependencies among assets. |
| [Custom Asset Builders](asset-pipeline-asset-system-programming.md) | Learn how to write customer asset builders for new or non-standard formats. |
| [Asset Browser](asset-browser-intro.md) | Learn how the Lumberyard Asset Browser tool lets you browse and work with the assets in your game project. |
| [Asset Bundler](asset-bundler-intro.md) | Learn how the Lumberyard Asset Bundler helps you organize and package game assets ahead of delivery. |
| [FBX Settings](fbx-intro.md) | Learn how FBX Settings exports meshes, actors, motions, and PhysX meshes for use in Lumberyard. |
| [Python Asset Builder](python-asset-builder-intro.md) | Learn how to write custom asset builders in Python. |

## Track View Editor Nodes

### Track View Editor Nodes

The Track View supplies a range of nodes, each with its own job. Whatever belongs to the sequence counts as a *node*. A node may point at an existing component entity or be one you add to a sequence. The tree view's top node is the sequence itself, with every other node listed beneath it.

**Topics**
+ [Component Entities and Component Nodes](cinematics-track-view-nodes-component-entity.md)
+ [Comment Node](cinematics-track-view-nodes-comment.md)
+ [Console Variable Node](cinematics-track-view-nodes-cvar.md)
+ [Director (Scene) Node](cinematics-track-view-nodes-director.md)
+ [Environment Node](cinematics-track-view-nodes-environment.md)
+ [Event Node](cinematics-track-view-nodes-event.md)
+ [Material Node](cinematics-track-view-nodes-material.md)
+ [Shadows Setup Node](cinematics-track-view-nodes-shadows.md)
+ [Full Screen Effect Nodes](cinematics-track-view-nodes-full-screen-intro.md)

## Using Multiple Skin Attachments for an Actor

### Using Multiple Skin Attachments for an Actor

Multiple skin attachments let you give an actor or character swappable parts like a hat or a belt. The meshes for these extra attachments may live inside one FBX file or be split across several FBX files. As you decide between a single FBX file and multiple ones, weigh the following:

**Topics**
+ [Using a Single FBX File](#component-actor-single-fbx)
+ [Using Multiple FBX Files](#component-actor-multiple-fbx)

**Single FBX file with all skinned attachments (meshes) embedded**
+ Suits an actor that has only a small number of added or active attachments.
+ Slows things down at first with Asset Processor, particularly when meshes are high fidelity. The eventual runtime performance, though, matches that of multiple FBX files.
+ Cuts down on the number of FBX files to track, at the cost of flexibility when modifying assets.

**Multiple FBX files, each embedded with a skin attachment (mesh) that can be applied to an actor.**
+ Several source files to track across a project.
+ Lets several content creators work the meshes however they need.
+ Asset Processor produces an `.mtl` (material) file per FBX whether or not you plan to share materials.

Whichever route you take, single or multiple FBX files, you create one actor for every skinned mesh attachment. Going the single-FBX route calls for a bit of extra setup in the **FBX Settings** tool.

For more information, see [Customize FBX asset export with FBX Settings](fbx-intro.md).

To grab the assets used in the sections below, see [Amazon Lumberyard Downloads] and pick the Lumberyard characters file.

### Using a Single FBX File

With one FBX file holding several meshes, you must build an actor per attachment. A cowboy character, for example, would be one actor, while his swappable hat and belt each have to be added as further actors.

**To add multiple actors from a single FBX file in the FBX Settings tool**

1. In Lumberyard Editor's **Asset Browser**, right-click the `.fbx` file holding your meshes and choose **Edit Settings**.

1. On the **Actors** tab, click **Add another actor**.

One actor representing your character should be present already. Whatever further actors you add serve as the attachments, such as articles of clothing.

1. For the **Actor** group, type the actor name, such as *cowboy_hat*, and then click the mesh icon to choose the mesh you want as an attachment.

1. Inside the **Select nodes** dialog box, pick the mesh, then click **Select**.

Your **Actor** groups should now resemble the following.
**Example**

1. Click **Update** to store your settings and shut the **FBX Settings** tool.

1. In the **Asset Browser**, browse to the folder holding your FBX file to see your actor files. The primary actor shows up alongside each attachment you added.
**Example**

In the **Asset Browser**, one FBX file carries both the primary actor and the attachments.

### Using Multiple FBX Files

When each skin attachment gets its own FBX file, Asset Processor automatically produces an **Actor** file per FBX file. Touch the **FBX Settings** tool only when you want to override Asset Processor's default behavior.

**Example**
In the **Asset Browser**, several FBX files each hold a distinct actor file.

## Blast Family component

### Blast Family component

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **Blast Family** component switches on destruction simulation through the NVIDIA Blast library and lets you configure the simulation's properties. It pairs with the **Blast Family Mesh Data** component. This topic covers the **Blast Family** component's properties.

The [NVIDIA Blast gem](nvidia-blast.md) supplies the **Blast Family** component.

For guidance on putting the **Blast Family** component to use, see [Simulated destruction with NVIDIA Blast](nvidia-blast-intro.md).

### Blast Family component properties

**Blast Asset**
The blast asset to drive the destruction simulation.

**Blast Material**
A blast material drawn from the blast material library. Blast materials set how much damage assorted forces inflict on the bonds keeping a fractured asset together, and how much damage it takes to set off destruction. For more information, see [Specify destruction properties with Blast materials](nvidia-blast-materials.md).

**Physics Material**
The physics material for the blast asset. Physics materials lay out physical traits such as friction.

**Collision Layer**
The collision layer for this **Blast Family**.

**Collides With**
The collision group whose layers this **Blast Family** collides with.

**Simulated**
When ticked, this **Blast Family**'s collision joins the PhysX simulation.

**In Scene Queries**
When ticked, this **Blast Family**'s colliders become reachable by scene queries.

**CCD Enabled**
When ticked, this **Blast Family** runs continuous collision detection. **CCD** helps keep collision detection accurate for fast-moving objects.

**Tag**
Assign a tag to this **Blast Family**. Tags make it easy to single out components from script or code.
