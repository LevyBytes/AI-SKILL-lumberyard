# Creating And Switching Game Projects, Memory Management, Global Environment Lighting, Fbx Settings Physx Export

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating and Switching Game Projects; Memory Management; Global Environment Lighting; FBX Settings PhysX export.

## Creating and Switching Game Projects

### Creating and Switching Game Projects

| --- |
| This feature is in [preview] release and is subject to change.  |

Use the Project Configurator to create and adjust the options that govern how a game project builds and edits. With it you can do the following:
+ Create a game project
+ Enable or disable gems (code and assets files) for your game project
+ Switch game projects

**Topics**
+ [Project Templates](#project-configurator-templates)
+ [Creating a Game Project in Lumberyard](#creating-a-game-project)
+ [Choosing a Game Project to Open](#project-configurator-launch-projects)
+ [Switching Game Projects](#project-configurator-different-project)

### Project Templates

When you build your game project in the Project Configurator, these templates are available:

### Empty Template

The **Empty** template carries only the bare minimum the editor needs to load and run a game project:
+ **CryLegacy** – Lets the editor and launcher load a game project containing legacy code
+ **Legacy Game Interface** – Lets the editor and launcher load a game project containing legacy game interface code
+ **LyShine** gem – Opens up access to Lumberyard's in-game UI system
+ **Maestro** gem – Opens up access to cinematics features

### Default Template

The **Default** template extends the **Empty** template and switches on the following gems to deliver basic game-development features:
+ **Amazon GameLift** – Gives you the means to use this service and spin up game sessions
+ **Camera** – Bundles a basic camera component for runtime rendering
+ **ChatPlay** – Bundles the interface for firing events off of Twitch chat activity
+ **Cloud Canvas** – Offers visual scripting to back your game's backend with AWS services
+ **Gestures** – Permits gesture-based input such as click/tap, drag, hold, pinch, rotate, and swipe
+ **Http Requestor** – Adds the ability to handle HTTP and HTTPS requests
+ **In-App Purchases** – Delivers the in-app purchasing API for Android and iOS
+ **Input Management Framework** – Turns input into user-defined gameplay events
+ **LyShine** – Opens up access to Lumberyard's in-game UI system
+ **PBS Reference Materials** – Bundles a set of reference materials and texture assets built for physically based shading
+ **Physics Entities** (Legacy) – Supplies physics entity modifiers for simulating physical events
+ **Primitive Assets** – Supplies primitive objects you can manipulate in your level

To view which gems the **Default** template switches on, create a project from it and choose **Enable Gems**.

The **Default** template additionally tosses in a simple level for practicing component and entity manipulation in the editor and experimenting with other assets across a neutral, gray space. Within that level sit a camera, one light, a reflections environment probe, and physics-enabled primitive objects. Those objects are supplied by the [Primitive Assets Gem](gems-system-gem-primitive-assets.md).

**Note**
When creating your game project, we suggest the **Default** template along with its gem set. It gets you designing and developing fast. A few of the template's gems are optional.
For a bare project lacking the optional gems, go with the **Empty** template. It produces a basic project carrying the minimum features needed to begin a game.

### Creating a Game Project in Lumberyard

A game project can be created either through the Project Configurator or from the command line. Creating one also produces:
+ A game gem holding your game-specific code. It's named for your game project and sits in the `MyNewProject\Gem` directory.
+ A Visual Studio solution file specific to your game.

------
#### [ Project Configurator ]

**To create a game project in the Project Configurator**

1. Open the Project Configurator however you prefer:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Configure project**
   + Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. As an example, with Visual Studio 2017 as the build platform, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. In the Project Configurator, click **Create new**.
**Note**
Should **Create new** be unavailable, open Lumberyard Setup Assistant and select **Compile the game code**.
In Lumberyard version 1.23, creating new projects requires that the following options be selected:
**Run your game project**
**Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
**Compile the game code*** – Compile the game code to include any changes that you have made
**Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
**Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
*Selecting any of these may require extra steps, such as installing Microsoft Visual Studio. When that's the case, those steps appear on the **Install software** and **Required SDKs** pages. Follow Lumberyard Setup Assistant's instructions to get the software and third-party SDKs that aren't already installed.

1. In the **Create a new project** window, do the following:

1. Enter a name for your project.

Only alphanumeric characters are allowed. Steer clear of special characters or spaces in the name. Avoid lone C++ keywords like if, while, break, new, and virtual.

1. Choose one of the following: **Default** or **Empty**.

1. Click **Create project**.

1. After your project is created, click **Continue**.

1. In the Project Configurator, pick the new project and click **Set as default** so Lumberyard Editor loads it by default.

1. (Optional) Click **Enable Gems** to attach gems to your project.
**Note**
If you chose **Code & Assets** gems, you have to build your project.

1. At a command-line prompt, go to the `lumberyard_version\dev\` directory.

1. To configure Lumberyard, enter the following command.

```
      lmbr_waf configure
      ```

1. Build the game project.
**Note**
In Lumberyard version 1.23, that first build of a new project can take a while. On higher-end systems it may run roughly an hour.

For more, see [Building Lumberyard projects](game-build-intro.md).

1. Close the Project Configurator.

1. Open Lumberyard Editor however you prefer:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Launch editor**
   + Launch `Editor.exe` from one of these directories:
     + For Visual Studio 2017: `lumberyard_version\dev\Bin64vc141`
     + For Visual Studio 2019: `lumberyard_version\dev\Bin64vc142`

------
#### [ Command Line ]

When creating a game project from the command line, entering `lmbr` lists every command available to you through [Lmbr.exe](lmbr-exe.md).

**To create a game project from a command line**

1. At a command-line prompt, go to the following directory:

`lumberyard_version\dev\Tools\LmbrSetup\Win\`

1. To create your project, enter the following command.

```
   lmbr projects create MyNewProject
   ```

1. To mark your new project as the default or active one, enter the following command.

```
   lmbr projects set-active MyNewProject
   ```

1. To set Lumberyard up to run this project, go to the following directory: `lumberyard_version\dev\`

1. Enter the following command.

```
   lmbr_waf configure
   ```

1. Build the game project.

For more, see [Building Lumberyard projects](game-build-intro.md).

------

### Choosing a Game Project to Open

Use the Project Configurator to choose the default game project that Lumberyard Editor opens.

**To open a game project**

1. Open the Project Configurator however you prefer:
   + From the desktop, double-click the Project Configurator icon
   + Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. As an example, with Visual Studio 2017 as the build platform, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. On the **Summary** page, pick the project and click **Set as default**.

1. (Optional) Click **Enable Gems** and choose the extra features and assets you want on hand to design your game. Picking a gem marked **Code & Assets** means you have to build your project from a command line.

For more, see [Building Lumberyard projects](game-build-intro.md).

1. (Optional) Choose **Advanced Settings** and confirm the **System entity** and **Memory** settings suit your project.

1. Close the Project Configurator.

1. Once the default project is set, open Lumberyard Editor however you prefer:
   + From the desktop, double-click the Lumberyard Editor icon
   + For Visual Studio 2017, go to the `lumberyard_version\dev\Bin64vc141` directory and double-click `Editor.exe`
   + For Visual Studio 2019, go to the `lumberyard_version\dev\Bin64vc142` directory and double-click `Editor.exe`

On that first launch, and every time you change projects, Asset Processor runs in the background. It looks after your assets and project files. As Lumberyard Editor comes up, you'll see status messages appear.

For more, see [Using Asset Processor](asset-pipeline-processor.md).

### Switching Game Projects

Switching projects means you have to close Lumberyard Editor first. Then, with the Project Configurator, you name a different project along with its gems and system settings for the editor to open.

When switching projects, you can name the following:
+ Name of the project to open
+ (Optional) Gems enabled for the project
+ (Optional) System settings for the editor to use

**To switch game projects**

1. In Lumberyard Editor, choose **File**, **Project Settings**, **Switch Projects**.

1. The Project Configurator can't open until Lumberyard Editor is closed. In the dialog box, choose **Save**.

1. Follow the steps in [Choosing a Game Project to Open](#project-configurator-launch-projects).

## Memory Management

### Memory Management

For memory work in Lumberyard, rely on the AZ memory management calls, and steer clear of static variables whose constructors either allocate memory or attach to EBuses.

### Memory Allocations

Follow these recommended practices whenever you allocate memory:
+ Avoid calling `new`, `malloc`, and comparable allocators on their own. Route allocations through the AZ memory manager instead, via `aznew`, `azmalloc`, `azfree`, `azcreate`, and `azdestroy`.
+ Specify the allocator in each class.
+ Use child allocators. So that resource usage stays tagged and traceable, a new gem or subsystem should declare its own allocator or build a `ChildAllocator` that points back to an existing one. For a worked example of building a child allocator, see [Creating an Allocator](memory-allocators.md#memory-allocators-creating-an-allocator).

**Reason**: Rather than a raw system allocator like the managed memory found in C# or Java, Lumberyard's core AZ systems deliver a memory-managed environment. Within Lumberyard, those core AZ systems supply speed, safety, and the tooling needed to track how memory is used.

To read up on Lumberyard's allocator scheme and how new allocators work, see [Manually Allocating Memory](memory-allocators.md#memory-allocators-manually-allocating-memory).

### Memory Issues Caused by Static Variables

When you write the constructors and destructors of static variables, steer clear of all of the following:
+ Allocating memory with the AZ memory allocator system.
+ Deallocating memory with the AZ memory allocator system.
+ Connecting to EBuses
+ Disconnecting from EBuses.

The same restrictions hold for global static variables, function-local static variables, and containers alike.

**Reason:** The memory of Lumberyard's classes and container types is handled through the AZ memory allocator system. The catch is that class static variables and containers may try to reach that system either before it has been created or after it has already been torn down. Bear these points in mind:
+ During application startup, or as a gem loads, a crash is possible if a static variable reaches for the AZ system allocator before that allocator has come into existence.
+ During shutdown, a crash is possible if a static variable tries to free memory back to the AZ system heap once the AZ system allocator is gone.

Keep in mind that a static variable lives until the module that declares it is unloaded. Inside statically linked libraries, that means a static variable persists for the whole run of the application.

### Static Local Variable Example

The sample code below, drawn from the Lumberyard version 1.17 AzFramework (`\dev\Code\Framework\AzFramework\AzFramework\Physics\DefaultDebugDrawSettings.h`), relies on function-static container variables whose destructors depend on `AZ::SystemAllocator`.

**Example**

```
namespace Physics
{
    AZ_INLINE void GetDefaultDebugDrawSettings(DebugDrawSettings& settings)
    {
        static AZStd::vector<Vec3> cryVerts;      // These function static container variables use AZ::SystemAllocator.
        static AZStd::vector<ColorB> cryColors;
        //...
    }
}
```

Out of the box, the `AZStd::vector` class draws on the `SystemAllocator`. Calling this function during application shutdown, at a point where `SystemAllocator` is already gone, triggers a deletion against a heap that no longer exists.

### Global Static Variable Example

During startup, the code below tries to build a global static variable whose constructor attaches to an EBus:

**Example**

```
// Example of a global static variable that connects to an EBus.
namespace LmbrCentral
{
    // Wraps an IMaterial pointer so that BehaviorContext can use it.
    class MaterialHandle
        : public AZ::RenderNotificationsBus::Handler
    {
    public:
        AZ_CLASS_ALLOCATOR(MaterialHandle, AZ::SystemAllocator, 0);
        AZ_TYPE_INFO(MaterialHandle, "{BF659DC6-ACDD-4062-A52E-4EC053286F4F}");
        MaterialHandle()
        {
            AZ::RenderNotificationsBus::Handler::BusConnect();
        }
//...
// Later in the code, a MaterialHandle in global space is declared:
MaterialHandle g_defaultMaterialHandle;
```

This code brings the engine down the moment the module holding the global definition is loaded. The global's constructor reaches for the EBus, but the EBus system isn't ready yet, because it depends on an environment variable owned by a module that hasn't been initialized at that point.

## Global Environment Lighting

### Global Environment Lighting

****

| --- |
| This topic references tools and features that are [legacy](ly-glos-chap.html#legacy). If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem](gems-system-cryentity-removal-gem.html) using the [Project Configurator](configurator-intro.html) or the [command line](lmbr-exe.html). To learn more about legacy features, see the [Lumberyard Legacy Reference](lumberyard-legacy.pdf). |

Lighting a whole level globally is done with a global environment probe (sometimes called a global light probe) together with the cubemap it generates.

A great deal of Lumberyard's physically based lighting runs through environment probes — accurate shadow colors, ambient diffuse values, and specular reflections among them. Probes also supply bounce lighting, pulling colors from their surroundings and feeding them straight into the diffuse color of any materials within their radius.

As you position environment probes throughout a level, mind the way probes are layered and ordered as you move from global to local probes.

A global environment probe belongs in every level. Global probes blanket the whole level with ambient lighting computed from where the probe sits. Beyond a global probe, a level might also carry one or several local probes. See [Local Environment Lighting](enviro-lighting-local.md) for details on local probes.

The probe exposes a number of configurable properties, listed in the table that follows, all adjustable from the **Rollup Bar**.

EnvironmentProbe Properties

**Active**
Switches the probe on or off.

**BoxSizeX, BoxSizeY, BoxSizeZ**
Gives the probe's XYZ extent. Probes appear as cubes in the level. Use values big enough to cover the whole level when the probe is global.

**Diffuse**
Picks the light's diffuse color. Set to **255,255,255**.

**DiffuseMultiplier**
Brightens the light. Set to **1**.

**SpecularMultiplier**
Scales how bright the specular color is. Set to **1**.

**AffectsThisAreaOnly**
Set the parameter to **False** so the lights reach into other vis areas.

**AttenuationFalloffMax**
Tunes the falloff (0–1) so edges can be soft or hard. At 0.8, falloff kicks in at 80% along the box boundaries. Use **0** for a global probe, meaning no falloff.

**IgnoresVisAreas**
Decides whether the light reacts to vis areas. Set to **True** for a global probe.

**SortPriority**
Determines which probe carries more visual weight and thus ranks higher. Use **0** for a global probe, then raise the value on local probes, where larger numbers mean more localized probes.

**deferred_cubemap**
Points to where the cubemap texture file lives.

**BoxHeight**
Tunes the cubemap box's height.

**BoxLength**
Tunes the cubemap box's length.

**BoxProject**
Once enabled, Lumberyard takes the cubemap box's size into account.

**BoxWidth**
Tunes the cubemap box's width.

**To generate a global cubemap**

1. From the **Rollup Bar**, under **Objects**, choose **Misc**, **EnvironmentProbe**.

1. Click to drop the probe into your level.

1. Under **EnvironmentProbe Params**, keep **cubemap_resolution** at its default of **256** — the resolution that performs best.

1. Tick the **preview_cubemap** check box so the cubemap shows in your level.

1. Under **EnvironmentProbe Properties**, set the property values below to make the probe global:
   + **BoxSizeX**, **BoxSizeY**, and **BoxSizeZ** values: Large enough to span the entire level
   + **Diffuse **color value: 255, 255, 255
   + **DiffuseMultiplier** and **SpecularMultiplier** values: 1
   + **SortPriority**: 0
   + **AttenuationFalloffMax**: 0
   + **IgnoreVisAreas**: True (check box selected)

1. Choose **Generate Cubemap**. Lumberyard writes three textures into **textures\cubemaps*your_level*** — a diffuse map, a specular map, and the source `.tif` file.

1. Verify the cubemap by building a smooth, reflective sphere entity and placing it close to the probe. A surface that doesn't match its surroundings means the cubemap needs regenerating.

1. Choose **Generate Cubemap** once more. This folds in object reflections from the first generated cubemap for extra realism.

1. Hide the sphere entity by ticking its **HiddenInGame** check box, located under **Entity Params** in the **Rollup Bar**.

## FBX Settings PhysX export

### FBX Settings PhysX export

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

**Actors** and **Meshes** need PhysX colliders so they can handle collision detection, raycast hit detection, overlap testing, and PhysX simulation. Simple parametric primitive shapes in the **PhysX collider** component can stand in as colliders, but plenty of cases call for colliders that hug the render mesh far more closely than basic shapes do.

Inside **FBX Settings**, the **PhysX** tab offers a wide range of options for producing PhysX colliders that strike the right balance of resolution and performance for whatever you're doing.

### Export PhysX colliders

1. Drop your `.fbx` file into a subfolder of your project at `lumberyard_version\dev\your_project`. That `.fbx` file may hold a mesh or an actor.

As an alternative, use **Import** on the **File** menu in Lumberyard Editor to bring the `.fbx` file into your project by copy or move.

1. Track down the `.fbx` in **Asset Browser**.

1. Right-click that `.fbx` in **Asset Browser** and pick **Edit Settings** to bring up **FBX Settings**.

1. Inside **FBX Settings**, on the **PhysX** tab, click the **Hierarchy** button next to **Select meshes** and confirm that only the meshes the **PhysX group** needs are checked in the mesh list.

Those selected meshes can be the visible render meshes, or meshes authored as physics colliders in a content creation application.

Click **Add another physxmesh** to spin up more PhysX mesh groups. Each mesh group produces at least one runtime `.pxmesh` asset. A PhysX mesh group can hold any number of meshes from the **Select meshes** list.

1. Configure the properties on each PhysX mesh group, adding modifiers to them as needed.

Reach for the **Export as** property to produce the right kind of PhysX colliders for your scenario. **Export as** offers three options plus one property worth understanding:
**Triangle mesh**
Triangle mesh builds a triangle mesh collider out of the chosen meshes. Because they can mirror the shape of the visible render mesh faithfully, triangle mesh colliders can deliver high-precision collisions. Their complexity and non-convex nature, though, can cost more performance than convex and primitive colliders. Triangle mesh colliders work only on static and kinematic entities.
**Primitive**
Primitive either takes the chosen primitive shape or works out the best-fitting primitive shape for the collider from the selected meshes, then fits that shape automatically over them. The available primitive shapes are box, sphere, and capsule. Primitives give the best simulation performance, but may not hug the visible render mesh's shape closely. They work on static, kinematic, and dynamic entities.
**Convex**
Convex produces a convex hull wrapped around the chosen meshes. A convex collider tracks the visible render mesh's shape more faithfully than a primitive does, for a small performance hit. Convex colliders work on static, kinematic, and dynamic entities.
**Decompose Meshes**
While building **Primitive** or **Convex** colliders, you can choose to decompose meshes. Switched on, **Decompose Meshes** splits the selected meshes into roughly convex pieces, then fits a primitive or convex hull to each piece. The outcome is many small colliders that follow the visible render mesh's shape more closely. It's handy for auto-generating colliders on characters and other complex meshes without hand-authoring colliders in a content application or fitting primitive colliders by hand.

For more on **PhysX mesh group** properties and modifiers, see [FBX Settings PhysX tab](fbx-settings-physx-tab.md).

1. Click the **Update** button in the bottom-right of the **FBX Settings** window. A **File progress** window appears showing any issues hit during asset processing. Click **OK** to dismiss the **File progress** window. This either creates or updates the `.assetinfo` file. **Asset Processor** then processes the `.fbx` on its own and produces the runtime `.cgf` files for meshes, `.pxmesh` files for PhysX, and `.mtl` files for materials.

1. Close the **FBX Settings** window.
**Note**
After you make changes and close **FBX Settings**, a pop-up may warn about unsaved changes. That's a known issue you can ignore.
