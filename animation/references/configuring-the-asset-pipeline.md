# Configuring The Asset Pipeline, Using Resource Compiler, Best Practices For Working With Skinned Meshes For Animation, Add Cloth Colliders To Actors

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Configuring the Asset Pipeline; Using Resource Compiler; Best Practices for Working with Skinned Meshes for Animation; Add Cloth Colliders to actors.

## Configuring the Asset Pipeline

### Configuring the Asset Pipeline

**Important**
For adding asset types to the pipeline, the Asset Builder SDK is now favored over the legacy `rc.exe` program. Rather than using `rc.exe`, build a builder module that you derive from the `BuilderSDK`; these modules configure themselves. For how-to guidance and examples on writing builders that handle your own asset types, see [Creating a Custom Asset Builder](asset-builder-custom.md). Steering away from the old `rc.exe` pipeline is recommended, though it remains available should you have legacy code.

You configure the Lumberyard asset pipeline by editing the `\dev\AssetProcessorPlatformConfig.ini` file that the `rc.exe` program reads. Adding your own asset types is a matter of changing the file's sections that this document covers. Once you check your config-file changes in, the asset versions on your collaborators' machines update on their own — so there's no need to refresh the cache by hand on each coworker's computer.

There are six sections in `AssetProcessorPlatformConfig.ini`. The `.ini` file follows the standard Qt/Windows `.ini` formatting rules: a semicolon marks the start of a comment, and square brackets enclose named sections.

**Important**
Inside `.ini` files, backslashes carry special meaning. To write a literal backslash, you have to precede it with a second backslash. The asset processor and asset pipeline sidestep file-path trouble by using forward slashes for path names. Even so, any backslashes you put inside regular expressions need escaping as well so the regex system reads them correctly. For instance, you'd write the regular expression `.*\/Levels\/.*` like this:

```
.*\\/Levels\\/.*
```

Alongside the `AssetProcessorPlatformConfig.ini` file (which lives in the `/lumberyard_version/dev` directory), you can also bring in the following:
+ `AssetProcessorGamePlatformConfig.ini` – Drop this file in your game project folder to override any project-specific configurations. The end configuration is what you get from merging both files, and because the `AssetProcessorGamePlatformConfig.ini` file is read last, it wins.
+ `AssetProcessorGemConfig.ini` – Place this file in the gem folder so an enabled gem can shape the asset processor configuration. The effect resembles editing the root file, only without leaving permanent marks on it. As an example, you could add an `AssetProcessorGemConfig.ini` file for the Cloud gem to the `/lumberyard_version/dev/Gems/Clouds` directory.

You arrive at the final configuration by merging the following files in this order:
  + `dev/AssetProcessorPlatformConfig.ini`
  + `dev/Gems/GEM_NAME1/AssetProcessorGemConfig.ini`
  + `dev/Gems/GEM_NAME2/AssetProcessorGemConfig.ini`
  + `dev/Gems/GEM_NAME3/AssetProcessorGemConfig.ini`
  + `your_project_folder/AssetProcessorGamePlatformConfig.ini`

### Platforms Section

Two subsections sit inside the `Platforms` section:
+ `Platform Definition` – Defines which platforms exist when you use the `[Platform platformName]` section header.
+ `Platforms` – Defines which of the platforms are enabled by default in your project.

### Platform Definition Subsection

The subsections below are where you define an operating system together with its attributes. The operating system's name goes in the section header — `pc` or `ios`, for example.

```
[Platform pc]
tags=tools,renderer
```

```
[Platform ios]
tags=mobile,renderer
```

You're able to define the `tags` attribute and pin tags onto an operating system, which lets you drive behavior off those tags. For instance, you could opt to compile textures on every operating system carrying the mobile tag rather than calling out operating systems one by one. Were you to bring more mobile operating systems into your configuration, the mobile tag would fold them in whenever you adjust behavior — sparing you from recompiling and reworking every rule and builder to account for the new operating systems.

### Platforms Subsection

The `Platforms` subsection is where you turn operating systems on and off for the whole project. Keep in mind that "disabling" means the game project leaves the named operating system out. Disable an operating system and its related assets get stripped out, freeing the disk space they took up.

In the example below, PC is on while the other operating systems sit commented out.

```
[Platforms]
pc=enabled
;es3=enabled
;ios=enabled
;osx_gl=enabled
```

Since an operating system defaults to `disabled`, the commented-out ones in the example stay off.

To switch on an operating system that's already in the `[Platforms]` subsection, delete the semicolon so its line is no longer commented out.

When an operating system you want isn't in the list, you can add it — but you'll also have to deal with OS-related differences such as image formats. That means changing the asset processor's code (and possibly the image compiler and other builders).

If you're on the `rc.exe` pipeline, the operating systems you name are passed along as parameters to the `rc.exe` program.

The operating system Lumberyard itself runs on is on by default, so that line can stay commented out. For instance, when Lumberyard is running on Mac, the `osx_gl=enabled` line can be left commented out.

Running `AssetProcessor.exe` or `AssetProcessorBatch.exe` on a build server lets you pick which operating systems to enable through this command-line parameter: `/platforms=comma-separated-list`

This command-line parameter switches on only the operating systems you list, no matter which host platform is running the tools.

The `platforms` command-line parameter accepts tags as well, for instance: `AssetProcessorBatch.exe /platforms=tools,es3`

### Jobs Section

Reach for the `Jobs` section to govern how many jobs run in parallel, as the example below shows.

```
; ---- The number of worker jobs, 0 means use the number of logical cores
[Jobs]
minJobs=1
maxJobs=0
```

A `maxJobs` value of zero means use as many cores as you've got. Set it to anything else and the cores in play are capped at the number you give.

### MetaDataTypes Section

Use the `MetaDataTypes` section to let the asset system know that certain file types are bound to other files sharing their folder. These declarations steer how side-by-side assets get compiled, as the example below shows.

```
[MetaDataTypes]
exportsettings=
animsettings=i_caf
Animations/SkeletonList.xml=i_caf
cbc=abc
fbx.assetinfo=fbx
```

The entries on each side of the equals sign name the file extensions of asset files living in the same folder. When a file bearing the left-hand extension changes, the file with the right-hand extension has to be rebuilt as well, provided it shares the same filename. Take the line `animsettings=i_caf`: it means a change to a file called `example.animsettings` triggers a recompile of `example.i_caf`.

Take the line `exportsettings=`: whenever any file ending in `.exportsettings` changes, every asset file whose name matches that `.exportsettings` file gets invalidated. For instance, a change to `MyImage.TIF.exportsettings` invalidates `MyImage.TIF`.

In the `Animations/SkeletonList.xml=i_caf` example, the left side isn't an extension but a particular file. Each time `Animations/SkeletonList.xml` changes (note that the forward slash signals a directory path), all files carrying the `.i_caf` extension are invalidated.

**Note**
With the Asset Builder SDK, you can spell out your dependencies on other files directly. That reduces how much the `[MetaDataTypes]` section matters.

### ScanFolder Section

Use the `ScanFolder` section to point the Asset Processor at specific folders whose assets it should watch. In the example below, the Asset Processor is directed to watch the `Editor` folder.

```
[ScanFolder Editor]
watch=@ROOT@/Editor
output=editor
recursive=1
order=30000
```

Add as many scan folders as you like, but give each one a name of its own. Because the scan folders go into a hash table keyed on the name in the square brackets, the name following `ScanFolder` has to be unique.

The aliases `@root@` and `@gamename@` serve as placeholders that keep things portable across the machines of other people working on the same project.

To make a scan folder OS-specific, turn to the `include` and `exclude` keywords. Either keyword can hold platform tags and/or platform identifiers. Leave the keyword out and every enabled operating system is included by default.

These are the parameters of the `ScanFolder` section.

****

| Entry | Description |
| --- | --- |
| watch=<foldername> | Watch this specific folder for assets. |
| output=<foldername> | Put the contents of this watch folder into the subfolder of the @assets@ folder called <foldername>. |
| recursive=1 | Recurse into subfolders. |
| order=30000 | Declares a priority order. The lower the number, the more "important" a folder is. The game folder for your project is always considered 0, the most important.  The `order` parameter affects only assets with the same name. For example, suppose you have an asset called `MyTexture.TIF` in two separate scan folders. If both asset files map to the same output file, then the asset file with the lower order number overrides the one with the higher. |
| include=<comma-separated platform tags or identifiers> | Contains the list of platforms or platform tags to include for the scan folder. Only enabled platforms are included. If you include a disabled platform, it will not be considered for the scan folder. |
| exclude==<comma separated platform tags or identifiers> | Contains the list of platforms or platform tags to exclude for the scan folder. |

**Notes**
+ Most of the time, naming an output folder isn't necessary. The output folder maps source folders onto subfolders of the cache. As a rule, folders holding assets drop straight into the cache, no subfolder needed.
+ A missing scan folder isn't treated as an error. That's deliberate, since it lets you keep optional asset folders around — handy for test cases, say.
+ Pulling folders out of the `ScanFolder` sections drops their corresponding assets from the cache. Where those assets had been overriding others, the overridden assets come back and once again become the primary assets.

### Exclude Section

Use the `Exclude` section to register file-path patterns the system should skip. As elsewhere in the `.ini` file, every backslash needs a leading backslash to escape it from `.ini` processing.

The example below leaves out alembic compression templates along with temporary animation-compression files.

```
[Exclude AlembicCompressionTemplates]
pattern=.*Presets\\/GeomCache\\/.*

[Exclude TmpAnimationCompression]
pattern=.*Editor\\/Tmp\\/AnimationCompression\\/.*
```

**Notes**
+ These regular expressions are standard `STD::regex` in extended form, and the usual `STD::regex` rules govern them.
+ Input paths always come through as absolute paths. To avoid filtering on the absolute path, lead your regular expressions with `.*`, the way the example does.
+ Any new exclude rules you add need their own unique name. The exact name is immaterial as long as no two collide.

### RC Section

Use the `RC` section to name files that the `rc.exe` program should process, or that should be copied as-is into the asset cache untouched. The `RC` section exists only for legacy RC modules and for declaring simple file copies into the cache.

What the `RC` section holds is a run of *recognizer descriptors*. Each one names a set of files (by glob or by pattern) along with what to do with them. Altering a recognizer's fields invalidates assets in keeping with the change you made.

**Important**
Since they don't touch the legacy `rc.exe` program, builders built as builder modules make no use of the `RC` section. Instead, they derive their configuration in code or read it from a custom config file. When you write your own `BuilderSDK` builder, leave the `RC` section alone.

The code block below lays out the syntax of the `RC` section.

```
[RC (recognizer name)]
; ---- Choose either pattern or glob. You cannot choose both.
pattern=(pattern to use to recognize these files)
glob=(glob to use to recognize these files)
params=(command line params/copy/skip)
(platformname)=(params)
lockSource=(true/false)
priority=(0...n) ; Higher numbers are more important.
critical=(true, false)
version=(0...n)
```

Each parameter and its options are laid out in the table below.

****

| `Parameter` | Description |
| --- | --- |
| pattern | A regular expression naming which files to process. Since regexes treat backslashes specially, double each one whenever you mean a literal backslash. |
| glob | A wildcard form, such as *.tif, that selects the binary glob files to process. |
| params | Three options are available for the `params` parameter. [See the AWS documentation website for more details] When the params, platform params, and tag params sections are all left out, `rc.exe` processes the file with its default options. Restrict processing to particular operating systems by giving `params` the value `skip` and then naming the platforms you want. Among the arguments you can hand `rc.exe` is `p` (for example `/p=pc`), which makes the program treat the asset as though it were the PC; pass whichever parameter fits the target platform. |
| (platformname)=(params) | Supplies parameters tied to one OS. Use the params parameter for defaults, then override them per operating system as needed through platformname=params. For instance, writing pc=/TEST replaces the PC defaults and passes /TEST to the rc.exe program.Can be `true` or `false`. When `true`, makes the job wait until it can secure an exclusive read/write lock on the source file. |
| (tagname)=(params) | Supplies parameters keyed to a tag, which generally win out over platform-keyed ones. As an illustration, the snippet that follows makes every platform fall back to the default parameters for `.tiff` files, yet any platform bearing the `server` tag is skipped.[RC tif] pattern=.*\\.tiff? server=skip |
| lockSource | The line below passes `/p=pc` to each `rc.exe` call: `server=/p=pc`. That lets the program handle assets like textures as though they were on the PC, even while it runs on the server. The default instead passes /p=server, which `rc.exe` might not understand. Where `lockSource` earns its keep is with applications that grab a file and then dribble data into it over time. If, say, a program takes a long while to write very large files, set `lockSource=true` so the asset isn't processed until that other application releases it. Because it sees little use and is generally expensive, reserve this parameter for cases where you truly have no other option. |
| priority | Sets a job's priority. A bigger number lifts the job higher in the queue. As a rule, give larger numbers to assets likely to be needed from the outset or that influence gameplay, so they compile sooner. `params` `copy` jobs carry a default priority of 1. |
| critical | Can be `true` or `false`. A critical job keeps the editor splash screen showing and holds the runtime's startup until every critical job is done. Flagging jobs critical guarantees they finish before the editor is permitted to start. Entire categories of assets can be marked critical. That helps with files consumed at startup, files that misbehave when not ready during bootstrap, or files that can't be reloaded live. Since critical jobs can delay the editor's first startup, going without them is always the better choice. Other routes include: building the editor or runtime so it can reload the asset live once compiled; or requesting an on-demand compile via the asset system bus, for which the public `CompileAssetSync` function is available. Browse the Lumberyard source code for examples. `params` `copy` jobs are critical by default. |
| version | Any versioning value you like. It defaults to 0. Raising the version number marks the named assets stale and triggers a rebuild. The `version` parameter is a handy way to force a rebuild of every asset of one kind. You might, for instance, adjust the compiler that builds some asset type. Then, once your `.ini` edits are committed, each worker that picks up the update automatically rebuilds its local copies of those assets. |

The example below shows how `.tiff` files get processed.

```
[RC tif]
pattern=.*\\.tiff?
params=/imagecompressor=CTSquish /streaming=1
es3=/imagecompressor=CTSquish /streaming=0
ios=/imagecompressor=CTSquish /streaming=0
; Streaming = 1 splits files.
lockSource=true
```

What this example does:
+ It declares a `recognizer` named `tif` (since `[RC tif]` is the name).
+ The `pattern` captures every file matching the regex `.*\.tiff?`. Note the backslash is escaped here.
+ The `params` parameter supplies the default arguments for invoking `rc.exe`. Here, `.tiff` files compile into the `/imagecompressor=CTSquish /streaming=1` format.
+ Streaming is switched off for ES3 and iOS, overriding the default set in the `params` parameter.
+ `lockSource` is `true` to sidestep clashes with outside tools that first make a zero-byte file, idle for several seconds, and only then write the data.

This next example shows how `.tiff` files inside the `GoldenImages` subfolder get processed.

```
; Feature tests use the raw .tif files for the golden image comparison.
[RC goldenimages]
pattern=.*GoldenImages\\/.*\\.tif
params=copy
```

What this example does:
+ It declares a `recognizer` named `goldenimages` covering any `.tiff` file in the `GoldenImages` subfolder.
+ Because the `params` parameter is `copy`, each `.tiff` file in the `GoldenImages` subfolder is copied to the cache without processing.

**Notes**

Both RC sections above sit in the same file, which carries some important consequences:
+ When multiple rules match the same files, they all fire together rather than one excluding another. Two rules aimed at the same file both run. The rules in the two examples would, for instance, both hit a file named `\dev\SamplesProject\textures\GoldenImages\myfile.tif`. Together they would produce both a `.dds` compressed `myfile.tif` and a plain uncompressed `myfile.tif` copied into the cache.
+ To set up an exclusive subfolder rule, craft exclusion patterns using inverse regex selectors.

The example below lays out a rule set meant to apply only to `.png` files. The two rules are written so that each `.png` file falls under exactly one of them.

```
  ;Example: Use the specified parameters to process all .png files except those in the libs/ui folder.
  [RC png-normal]
  pattern=(?!.*libs\\/ui\\/).*\\.png
  params=/imagecompressor=CTSquish /streaming=0
  lockSource=true
  ```

```
  ;Example: Process all .png files in the libs/ui folder using linear color space.
  [RC png-ui]
  pattern=(.*libs\\/ui\\/).*\\.png
  params=/imagecompressor=CTSquish /streaming=0 /colorspace=linear,linear
  lockSource=true
  ```

For additional examples, look at the stock `\dev\AssetProcessorPlatformConfig.ini` file.

### Common Problems

While troubleshooting, watch out for these traps.
+ Failing to escape your regular expressions with two backslashes. Keep in mind that one slash is stripped when the `.ini` file is parsed.
+ Duplicating a rule yet leaving its name unchanged. The rule `[RC png]` carries the name `png`. These names go into an unordered hash, so a second section also named `png` overwrites the first in arbitrary order. That behavior is by design. You can exploit it, for example, to let your game's `.ini` override certain sections or to set `skip` and bypass them. Otherwise, when adding new rules, give each a distinct name. The exact name doesn't matter as long as it's unique, which counts all the more for named sections like `Exclude` and `ScanFolder`.
+ Missing that every matching recognizer applies, not just the first one.
+ Forgetting to start your regular expressions with `.*`. Out of the box, the input files you name are read as absolute paths. That's deliberate, since it lets you include or exclude files by absolute path when that's your intent. Prefix with `.*` whenever you'd rather work in relative paths.

## Using Resource Compiler

### Using Resource Compiler

Resource Compiler turns certain assets into a format Lumberyard can work with, then keeps the converted, game-ready results in a cache that mirrors your project directory. That cache sits in the `\lumberyard_version\dev\Cache` directory. Resource Compiler can also build PAK files.

Asset Processor calls on Resource Compiler to convert new or changed assets in your Lumberyard directory automatically. The Resource Compiler program, `rc.exe`, lives in the `\lumberyard_version\dev\Bin64vc141\rc` directory.

Resource Compiler converts the following file types.

**ABC**
Alembic files

**CGF**
Legacy geometry format

`I_CAF`
Legacy animation format

**TIF, BMP, JPG, PNG**
[Image files](asset-pipeline-configuring-image-processing.md)

**FBX**
Geometry (static mesh) only. Doesn't convert new EMotion FX characters or animations.

**Note**
Everything else, such as characters and animation, goes through the BuilderSDK system instead. For more information, see [Creating a Custom Asset Builder](asset-builder-custom.md).

You can tailor how resources get converted by editing the `AssetProcessorPlatformConfig.ini`. For more information, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

The complete set of arguments available in `AssetProcessorPlatformConfig.ini` is at your disposal.

**To access a full list of arguments available for the `rc.exe` command line tool**

1. Open a command line.

1. Head to the `\lumberyard_version\dev\Bin64vc141\rc` directory.

1. Enter the following command:

```
   rc /help
   ```

To send the help text to a file, enter the following command:

```
   rc /help >file.txt
   ```

## Best Practices for Working with Skinned Meshes for Animation

### Best Practices for Working with Skinned Meshes for Animation

Consult the guidelines below as you work with skinned meshes destined for the **Animation Editor**.

**Topics**
+ [Creating Skinned Meshes for Actors](char-fbx-importer-create-skinned-meshes-best-practices.md)
+ [Exporting Actors and Motions](char-fbx-importer-export-actors-motons.md)
+ [Tutorials: Importing FBX Files as Actors and Motions](importing-fbx-files-as-actors-motions.md)
+ [Troubleshooting Skinned Meshes](char-fbx-importer-export-skinned-meshes-troubleshooting.md)
+ [Using Actor LODs to Optimize Game Performance](using-actor-LODs-optimize-game-performance.md)

## Add Cloth Colliders to actors

### Add Cloth Colliders to actors

****

| --- |
| This feature is in [preview](ly-glos-chap.html#preview) release and is subject to change.  |

Driving cloth simulation on actors brings extra realism and life to all of their motion, and bringing in cloth colliders amplifies that result considerably. Cloth colliders keep the cloth from passing through an actor's meshes. Enabling the NVIDIA Cloth Gem is a prerequisite for adding them.

For more information, see the [NVIDIA Cloth Gem documentation](nvidia-cloth.md).

### Add Cloth Colliders to an actor

1. In Lumberyard Editor, choose **Tools**, **Animation Editor**.

1. Inside the **Animation Editor**, at the right end of the menu bar, pick **Physics** from the drop-down list, which switches the layout.

1. Choose **File**, **Open Actor**, and select your actor.

1. Within the **Skeleton Outliner**, pick the joint you intend to attach the cloth collider to.

1. Right-click that selected joint, then choose **Cloth**, **Add collider**. Colliders you can add include capsules or spheres. They may also be copied across from Hit Detection, Ragdolls or Simulated Objects.
![[Add cloth collider to character.]](ui-cloth-add-collider-1.23.png)

1. The **Cloth Colliders** tab lists out the cloth colliders attached to the selected joint.

1. Tune the dimensions, offset, and rotation of the cloth colliders.
![[Adjust cloth collider added to character.]](ui-cloth-adjust-collider-1.23.png)

1. Choose **File**, **Save Selected Actors**.
