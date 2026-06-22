# Adding Third Party Libraries, Waf Module Files Wscript, Adding Ocean Wind, Create Global Or Localized Wind Forces With Physx ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding Third\-Party Libraries; Waf Module Files \(wscript\); Adding Ocean Wind; Create global or localized wind forces with PhysX; Working with Slices and Sequences.

## Adding Third\-Party Libraries

### Adding Third-Party Libraries

[Gems](gems-system-gems.md) are Lumberyard extensions you can switch on or off for any game project. That modularity pays off when you want to bring a third-party library into specific games: add the library to a new or existing gem, then enable that gem only for the projects you choose. Doing so confines the library to just the games that use the gem.

Bringing a third-party library into a gem involves these steps:

1. Pin down where the library's content files live—its include headers, static libraries, and/or shared libraries among them.

1. Write a definition file that describes the library.

1. Set up other gems or modules to use the library.

1. Run `lmbr_waf` configure to process the library definition files.

The example that follows walks these steps through adding a made-up third-party library to a gem. That library is a static library named "SuperLibrary" supporting both Windows and macOS, and the gem is named "MyGem".

### Step 1. Determine the Location of the Third-Party Library

Adding a third-party library to a gem means pointing at two locations: one for the library definition and one for the library contents.

### Definition File

The gem module looks for the third-party SDK `.json` definition file (here, `superlibrary.json`) inside a subdirectory called `3rdParty`. The gem directory layout below marks where the `lumberyard_version\dev\Gems\gem_name\3rdParty` directory sits.

```
+---\3rdParty
+---\Assets
+---\Code
|   +---wscript
+---\External
+---gem.json
```

### Library Files

Where the library code file goes isn't fixed, but a best practice is to tuck it inside the gem's directory structure under an `External\SDK_name` directory, like this:

`lumberyard_version\dev\Gems\gem_name\External\SDK_name`

The layout below shows the `External` directory holding the `SuperLibrary` directory within it.

```
+---\External
    +---\SuperLibrary
        +---\includes
             +---superlibrary.h
        +---\lib
             +---\win32
                 +----superlibrary.lib
             +---\osx
                 +----superlibrary.a
```

### Step 2. Create a Third-Party Library Definition File

Write a `.json` definition file for the third-party library. Building on the directory layout from the previous step, the third-party definition file `superlibrary.json` reads like this:

```
{
    "name": "SUPERLIBRARY",
    "source": "@GEM@/External/SuperLibrary",
    "description": "My Super Library",
    "includes": [
        "Include"
    ],
    "defines": [],
    "lib_required": "True",
    "platform": {
        "win_x64_vs2017": {
            "libpath": [
                "lib/win32"
            ],
            "lib": [
                "superlibrary.lib"
            ]
        },
        "win_x64_vs2019": "@win_x64_vs2017",
        "darwin_x64": {
            "libpath": [
                "lib/osx"
            ],
            "lib": [
                "superlibrary.a"
            ]
        }
    }
}
```

**Note**
An alias called `@GEM@` lives in the `source` key. That `@GEM@` alias stands for the root path of the current gem. The `source` key marks the base of the third-party library directory, against which the other paths from keys such as `includes` and `libpath` are resolved.
The `platform` key sections lay out where the platform-specific library files sit, keyed by the library identifier.

For more information, see [Creating Third-Party Library Configuration Files for Waf](waf-third-party-library-configurations.md).

### Step 3. Apply the Library to Modules or Gems That Require It

Once the third-party library definition is in place in the gem, that gem gets it automatically by default. For the gem to reach other modules, though, those modules have to add `SUPERLIBRARY` to their `uselib` list.

Any other gems (or the game gem) that need the gem-scoped third-party library have to declare a dependency on the gem that holds the library. So if you want a gem named OurGem to reach the `SuperLibrary` library in MyGem, OurGem's `gem.json` file has to declare a dependency on MyGem.

**Example**
In the `OurGem.gem.json` file, OurGem states its dependency on MyGem:

```
{
    "Dependencies": [
        {
            "Uuid": "981435f1646a4ccfbfd7733920c011b6",
            "VersionConstraints": [
                "~>0.1"
            ],
            "_comment": "MyGem"
        }
    ],
    "GemFormatVersion": 3,
    "Uuid": "1daafa0eaa544f64befb74a1cc719a9c",
    "Name": "OurGem",
    "DisplayName": "Our Gem",
    "Version": "0.1.0",
    "LinkType": "Dynamic",
    "Summary": "Our Gem",
    "Tags": ["Animation"],
    "IconPath": "OurGem.png",
    "EditorModule" : true
}
```

Within the `lumberyard_version\dev\Gems\OurGem\Code\wscript` file, the `uselib` key has to name `SUPERLIBRARY`:

```
def build(bld):
    bld.DefineGem(
        uselib      = ['SUPERLIBRARY'],
        file_list   = ['our_gem.waf_files']
    )
```

### Step 4. Configure and Validate the Library Definition

You're now ready to test your definitions with the Waf `configure` command, which processes third-party definitions. First, though, use the Project Configurator to confirm that the gem carrying the third-party library is enabled for the game project. For more information, see [Enabling Gems](gems-system-using-project-configurator.md).

From the engine root path, run the configure command:

```
lmbr_waf configure
```

When the `configure` command finishes successfully, the configured values land in the Waf variant cache files within the `BinTemp\c4che` directory.

The entries look much like the ones below in the variant cache file for the Microsoft Visual Studio 2017 profile configuration `lumberyard_version\dev\BinTemp\c4che\win_x64_vs2017_profile_cache.py`.

```
...
INCLUDES_SUPERLIBRARY = ['C:\\MyProj\\Lumberyard-1.16\\Gems\\MyGem\\External\\Include']
...
STLIBPATH_SUPERLIBRARY = ['C:\\MyProj\\Lumberyard-1.16\\Gems\\MyGem\\External\\lib\\win32']
...
STLIB_SUPERLIBRARY = ['superlibrary']
...
```

### Updating a Third-Party Library in a Gem

Updating a third-party library that's defined in a gem doesn't require a brand-new third-party definition file; you can update the one that already exists. As a best practice, drop the third-party library files into a version-named subfolder. For solid dependency tracking, we recommend bumping the gem version whenever you update a third-party library.

## Waf Module Files \(wscript\)

### Waf Module Files (wscript)

Wscript files are Python source files carrying a fixed name and a set of rules tied to the project folder. In every folder, Waf finds and runs that folder's wscript file. A wscript can recurse into one or more subdirectories, lay out the build script for one or more modules, or do both at once.

As the primary project script files, wscript files can hold:
+ Behavior tailored to particular Waf commands
+ A range of module types and entries
+ The folder's build rules
+ Compile, link, and other settings defined per project or per target platform

At the root folder Lumberyard ships a wscript file whose jobs are:
+ Bringing in every supported module and tool that applies to a platform
+ Pulling in all the scripts needed to configure and build the engine
+ Establishing the options you can pass on the command line or via the default user options file at `_WAF_/user_settings.options`
+ Recursing down into the root-level `Code` and `Engine` folders

A compiled python script named `lmbr_waf.bat` sits at the root and drives the Waf commands through the root `wscript` file.

### Lumberyard Engine Build Modules

To help express the build rules for system modules, the Lumberyard Waf system supplies these predefined build modules:

****

| Build Module | Description | Consumers | Project Type |
| --- | --- | --- | --- |
| CryConsoleApplication | Build module for generic console applications | ShaderCacheGen | Executable |
| CryDedicatedServer | Build module for dedicated (server) game project launchers | FeaturesTestsDedicatedLauncher | Executable |
| CryEditor | Build module for Lumberyard Editor project | Editor | Executable |
| CryEngineModule | Build definition for CryEngine modules. Standard CryEngine modules autogenerate an RC file, if applicable. | Cry3DEngine, CryAction, CryAISystem, CryAnimation, CryEntitySystem, CryFont, CryInput, CryLiveCreate, CryMovie, CryNetwork, CryLobby, CryPhysics, CryScriptSystem, CrySoundSystem, CryAudioImplMiles, CryAudioImplNoSound, CryAudioImplSDLMixer, CryAudioImplWwise, CrySystem, CryRenderD3D11, CryRenderOpenGL, CryRenderNULL, CryD3DCompilerStub | Shared Library (non-release), Static Library (performance, release) |
| CryEngineNonRCModule | Version of the CryEngineModule that does not attempt to create an RC file | CrySoundUnitTests, LyShine, AssetTaggingTools | Shared Library |
| CryEngineStaticModule | Build module to create static libraries | lua, md5, LZSS, Lzma, expat, DBAPI, zlib, lz4, PRT | Static Library |
| CryFileContainer | Build module that acts as a placeholder for source files | CryCommon, CryAudioCommon, EditorAudioControlsBrowser | Non |
| CryLauncher | Build module for game project launchers | FeaturesTestsLauncher | Executable |
| CryPipelineModule | Build module for pipeline components | CryExport2014, CryExport2015, CryExport2016, MayaCryExport22014, MayaCryExport22015, MayaCryExport22016 | Custom |
| CryPlugin | Build module for Lumberyard Editor plugins | AssetTagging, CryDesigner, EditorDesc, EditorAnimation, EditorFbxImport, EditorGameDatabase, SchematycPlugin | Shared Library |
| CryPluginModule | Build module for Lumberyard Editor plugin modules | EditorCommon, PerforcePlugin | Shared Library |
| CryResourceCompiler | Build module for the resource compiler application | ResourceCompiler | Executable |
| CryResourceCompilerModule | Build module for resource compiler modules | CryPhysicsRC, CryXML, CryPerforce, ResourceCompilerABC, ResourceCompilerFBX, ResourceCompilerImage, ResourceCompilerPC, ResourceCompilerXML | Shared Library |
| CryStandAlonePlugin | Build module for Lumberyard Editor standalone plugins (does not link to any engine shared libraries) | EditorAudioControlsBrowser,EditorMiles, EditorNoSound,EditorWwise, FBXPlugin, FFMPEGPlugin, MetricsPlugin, PrototypeEditorPlugin, StateMachineEditorPlugin, UiEditor | Shared Library |
| CryUnitTestLauncher | Build module for unit test launchers | UnitTestLauncher | Executable |

## Adding Ocean Wind

### Adding Ocean Wind

****

| --- |
| This topic references tools and features that are legacy. To work with legacy tools in Lumberyard Editor, turn the CryEntity Removal gem off by way of the Project Configurator or the command line. Additional information on legacy features lives in the Lumberyard Legacy Reference. |

You can recreate realistic wind and wave behavior on the ocean in your level.

**To set ocean wind parameters**

1. From Lumberyard Editor, open **Tools**, **Rollup Bar**.

1. In the **Rollup Bar**, on the **Terrain** tab, under **Terrain**, click **Environment**.

1. Under **OceanAnimation**, set these parameters:
   + **Wind Direction** – Gives the direction, in radians, that pushes the water texture crawl. Valid values: 0.0 to 6.28.
   + **Wind Speed** – Gives how often the water texture crawl refreshes.
   + **Wave Frequency** – Sets wave frequency. Lower values yield fewer, longer waves (deep ocean depth); higher values yield more, shorter waves (shallow ocean depth).
   + **Wave Height** – Sets wave height in meters through vertex displacement.

## Create global or localized wind forces with PhysX

### Create global or localized wind forces with PhysX

The **PhysX Force Region** component lets you produce wind forces that are either global or confined to a collider volume. These wind forces push on PhysX entities, such as **Cloth**, that can respond to wind.

1. Make an entity to serve as the wind provider.

1. Attach a **Tag** component to that entity. The **Tag** component is what marks the wind force as global or as localized to a collider volume.

1. Decide whether the wind provider should be global or localized. To find the value to use for the tag component, open the **File** menu and choose **PhysX Configuration**. Near the bottom of the **Global Configuration** tab is a section called **Wind Configuration**.

The **Wind Configuration** section carries a **Global wind tag** property and a **Local wind tag** property. Keep the defaults or change them however you like. The PhysX wind system uses these tags to spot entities that supply wind data.

For this example, use the **Global wind tag** property value. Within the entity's **Tag** component, add a tag element and set its value to **global_wind**.
**Note**
If you go with the **Local wind tag**, only entities sitting inside the volume of the **PhysX Collider** you build in the next step are affected by the wind.

1. Add a **PhysX Collider** component. With the **Local wind tag**, this collider sets the volume of the wind force. With the **Global wind tag**, the collider's size and position are irrelevant since the wind is global, though the collider still gives a handy visualization of the global wind force.

1. Set the **Shape** property of the **PhysX Collider** component to **Box**.

1. Scale and place the **PhysX Collider** component. Use the move tool to position the entity in the level, then set the **Box Dimensions** property on the **PhysX Collider** component as you wish.

1. Attach a **PhysX Force Region** component to the entity. The **PhysX Force Region** component is what generates the wind force.

1. On the **PhysX Force Region** component, enter **10.0** in the **Y** field of the **Direction** property to aim the wind force.

1. On the **PhysX Force Region** component, enter **50.0** in the **Magnitude** property to give the wind force its magnitude.

In **Perspective**, the PhysX collider box shows cones and vectors that indicate the direction of the wind force.

1. To try out the wind provider, add an entity that has a **Cloth** mesh. A sample slice asset is available to drag into **Perspective** from the **Asset Browser**. In **Asset Browser**, browse to `Gems\NvCloth\Assets\slices`. Find `cloth_locked_corners_two.slice` and drag it into **Perspective**.

1. With the **Move** tool, position the cloth entity. When using the **Local wind tag**, the cloth asset has to be placed within the **PhysX Collider** volume.

1. Press **Control + G** to run the wind simulation.

## Working with Slices and Sequences

### Working with Slices and Sequences

Building a track view sequence that contains entities held in slices, or adding a track view sequence inside a slice, follows the very same process as creating one in a level. The workflow doesn't change. That said, review the best practices below for working with slices and track view sequences.

For more about slices, see [Working with Slices](component-slices.md).

### Avoid External References

Like any reference inside a slice, an external reference made from within the slice will break once you also instantiate that slice in a different level.

Say you have a track view sequence inside a slice that also animates an entity outside the slice. Instantiate that slice in another level and the track view sequence can no longer locate the external animated entity. That entity's animation then applies to no entity at all.

To sidestep the problem, any entity driven by a slice's track view sequence should live in that same slice or in one of its child slices.

### Determine Which Instantiated Slice is in the Active Track View Sequence

Instantiating a slice that contains a track view sequence produces yet another track view sequence carrying the same name as the original slice.

**Example : Determine which sequence is active**

1. You create a track view sequence named *Seq* that is in a slice and you then instantiate that slice three times in the level.

1. In the Track View, the **Active Sequence** drop-down menu now lists *Seq* three times, once per instantiated slice. Since the slices share a name, it's not obvious which instance of the sequence you're editing in the Track View.

1. To work out which slice you're editing, go to the Track View, open the **Node Browser**, right-click the track view sequence, and from the context menu choose **Select in Viewport**.

1. In the **Entity Outliner**, you can see the selected slice instance and track view sequence that you are editing.

### Avoid Animating the Parent Entity in a Slice

When you instantiate a slice for a track view sequence, make sure parent entities go unanimated. Child entities can be animated, but a parent entity cannot be animated inside a slice.

**Example : Animate Child Entities in a Slice**
The **Entity Outliner** displays two **Parent** slices, each holding two child entities and a track view sequence.

In the Track View, the **ExampleSequence** animates only the slice's two child entities. The **Parent** entity can't be animated within a slice.

**Note**
The **[Transform](component-transform.md)** component animates in local space relative to its parent. Move a slice's root transform once it's instantiated and all the child entity animations inside move along with it. Instantiate the slice and relocate it, and the animations play back at that new spot.

### Avoid Setting a Director's Camera Track in a Sequence in a Slice

Assume that several slices could be instantiated and replaying the slice sequence simultaneously. That means a **Director** node setting the camera track in a sequence might be running at different local movie times at once. The order in which slice animations play can also shift from tick to tick. As a best practice, steer clear of the **Camera** track within **Director** nodes for sequences inside slices.

For more information, see [Director (Scene) Node](cinematics-track-view-nodes-director.md).
