# Game Startup Sequence, Using The Resource Compiler Image Tool, Importing Assets Into Lumberyard, Job Dependency For Asset Pipeline ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Game Startup Sequence; Using the Resource Compiler Image Tool; Importing Assets into Lumberyard; Job Dependency for Asset Pipeline; Live Reloading and VFS; Debugging Asset Processor; Enabling Asset Processor's Faster Scanning Mode; Intermediate JSON Data Format.

## Game Startup Sequence

### Game Startup Sequence

A compiled Lumberyard game boots in this order:

1. The game reads the `bootstrap.cfg` file, which must contain the following information at a minimum:
   + Name of the game, and optionally, the name of the game DLL, if it differs from the game name.
   + Whether or not to connect to the Asset Processor on startup or listen for an incoming connection instead.
   + Whether or not to wait for an established connection before proceeding.
   + Whether or not to enable the virtual file system (VFS), which allows you to read assets remotely from a connected computer instead of having to deploy them to the game device. This also is required for live reloading to function on non-PC operating systems.
   + Which kind of assets to load. For example, you could configure the Android runtime to load `es3` assets, or `pc` assets, or `metal` assets. This determines which directory the game looks in for the assets so that the appropriate directory is also used for VFS.

1. The `lyconfig_default.xml` file is read.

1. VFS comes up and is switched on, after which every file access routes through the VFS system. Apart from the `bootstrap.cfg` file, executables, DLLs, and the related OS files, nothing else needs deploying to the device; everything else can be reached remotely.

1. The `system_game OS_assets.cfg` file is read, where `assets` are the assets named in the `bootstrap.cfg` file.

## Using the Resource Compiler Image Tool

### Using the Resource Compiler Image Tool

Before the Resource Compiler image tool is available, you must install RC Shell Commands.

**Note**
The Texture Settings Editor is another way to manage texture settings for image files. For more information, see [Texture Settings Editor](texture-settings-editor.md).

**To install RC Shell Commands**

1. Open [Lumberyard Setup Assistant](lumberyard-launcher-using.md).

1. On the **Install plugins** page, click **Install**.

With RC Shell Commands installed, the Resource Compiler image tool becomes usable.

**To open the Resource Compiler image tool**
+ From within a file explorer, right-click an image file and choose **RC Open Image**.

The Resource Compiler image tool lists the image processing presets defined in the `rc.ini` file, which sits in the `lumberyard_version\dev\Bin64vc141\rc` directory. Pick a preset to create the `imagefilename.exportsettings` file you can commit to your source control.

**To select an image processing preset and save it to an .exportsettings file**

1. Within the Resource Compiler image tool, under **Preset**, pick a preset from the drop-down menu.

1. (Optional) For more on the preset settings, click **Show preset info**.

1. Choose any other options you'd like to change, such as [MIP Control](asset-pipeline-generating-mipmaps.md).

1. Click **Generate Output**.

Both your `imagefilename.exportsettings` file and the resulting `imagefilename.dds` output land in the same directory as your source image.

## Importing Assets into Lumberyard

### Importing Assets into Lumberyard

There's more than one way to bring assets into your Lumberyard game project directory.

### Importing Assets Manually into Lumberyard

You can import assets even when Lumberyard isn't running, and you can do it whenever you like.

**To import assets manually**

1. Head to your game project directory, such as `lumberyard_version/dev/My_Game_Project/Objects`.

1. Copy or move the assets into your game project directory. You could, for instance, add your `.cgf` files to the named directory.
   + With Asset Processor already running, it picks up the new files and readies them for Lumberyard Editor.
   + With Asset Processor not running, it will spot the new files on its own the next time you launch Lumberyard Editor.

### Importing Assets from Lumberyard Editor

**To import assets from Lumberyard Editor**

1. From Lumberyard Editor, choose **File** and then **Import**.

1. Browse to your assets and pick the files to add to your game project directory. Then click **OK**.

1. In the **Import Asset(s)** dialog box, the **Destination Folder** path defaults to the root of your game project directory. Click **Browse** to point at a subdirectory within your game project directory.
**Note**
You can import assets to a directory only in the current game project.

1. Decide between **Copy Files**, which pulls them from where they currently sit, and **Move Files**, then click **Import**. Copying means Asset Processor won't track later changes to the originals.

1. In the **Processing asset** dialog box, click **View status** to check on your assets.

### Tutorials: Importing Assets into Lumberyard

For a deeper look at importing your assets, see these video tutorials:
+ [Tutorials: Importing FBX Files as Actors and Motions](importing-fbx-files-as-actors-motions.md)
+ [FBX Settings mesh export](fbx-mesh-export.md)

## Job Dependency for Asset Pipeline

### Job Dependency for Asset Pipeline

Set up dependencies between assets so the Asset Pipeline works through them in the right sequence.

Within the Asset Pipeline, you build asset builders by way of the Asset Builder SDK. Taking the source files for your custom asset types, that SDK produces game-ready files, and it runs as its own executable, separate from Asset Processor. For more information about the Asset Builder SDK, see [Creating a Custom Asset Builder](asset-builder-custom.md).

For every asset builder registered against a particular source asset type:

1. The `CreateJobs` operation runs first; this is where you get to declare job dependencies.

1. The `ProcessJob` operation runs next; this is where your source files become game-ready assets.

A job's unique identity is a tuple made up of these parts:
+ **Job key** – Whatever key the builder hands back for that kind of job from inside its own `CreateJobs` function.
+ **Platform** – The job's platform identifier, usually matching the platform the job runs on.
+ **Source file** – The source file the job acts upon.

Lean on the job dependency feature to declare dependencies between jobs and tell Asset Processor to reprocess jobs under these conditions:

1. When another job's fingerprint changes. This is called a *fingerprint job dependency*.

1. When another job finishes processing. This is called *order job dependency*.

**Example 1: Fingerprint Job Dependency**
With a fingerprint job dependency, Asset Processor has to reprocess the job whenever some other job's fingerprint changes. You're free to declare as many fingerprint job dependencies as you need.
Give **Job A** a fingerprint dependency on **Job B**. Then, should **Job B**'s fingerprint shift, Asset Processor must reprocess **Job A**.

**Example 2: Order Job Dependency**
With an order job dependency, Asset Processor runs the job only once every order-dependency job it names has been processed. Here too you can declare any number of order job dependencies.
Suppose **Job A** carries an order job dependency on **Job B**. That forces Asset Processor to handle **Job B** first and **Job A** afterward.

**Example**
Say you want a builder that works on the output of the image compilation set for `example.tif` on the `pc` platform. In that case, look up that job's job key (for instance, "RC Image") and declare a dependency like this: `("RC Image," "pc", "example.tif")`

```
enum class JobDependencyType : AZ::u32
    {
        //!  Asset Processor should process the dependent job, if there is a change to the fingerprint of the job that it depends on.
        Fingerprint,

//! The dependent job should only run after Asset Processor processes the job it depends on.
        Order,
    };

//! Job dependency information that the builder will send to Asset Processor.
    struct JobDependency
    {
        AZ_CLASS_ALLOCATOR(JobDependency, AZ::SystemAllocator, 0);
        AZ_TYPE_INFO(JobDependency, "{93A9D915-8C9E-4588-8D86-578C01EEA388}");

SourceFileDependency m_sourceFile;
        AZStd::string m_jobKey;
        AZStd::string m_platformIdentifier;
        JobDependencyType m_type;

JobDependency() = default;

JobDependency(const AZStd::string& jobKey, const AZStd::string& platformIdentifier, const JobDependencyType& type, const SourceFileDependency& sourceFile);

static void Reflect(AZ::ReflectContext* context);
    };
```

For example code, see the CustomAssetExample gem. For source files related to builders, see the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder\CustomAssetExampleBuilderWorker.cpp` file.

**Example**
The code sample below shows how to declare a job dependency from inside a builder.

```
for (const AssetBuilderSDK::PlatformInfo& platformInfo : request.m_enabledPlatforms)
 {
 AssetBuilderSDK::JobDescriptor descriptor;
 descriptor.m_jobKey = "Compile Example";
 descriptor.SetPlatformIdentifier(platformInfo.m_identifier.c_str());
 AssetBuilderSDK::SourceFileDependency sourceFile;
 sourceFile.m_sourceFileDependencyPath = "test.examplesource";
 // We are declaring a fingerprint job dependency for this job on any job of "test.examplesource" which has job key "Compile Example " for every enabled platforms
 AssetBuilderSDK::JobDependency jobDependency("Compile Example", platformInfo.m_identifier.c_str(), AssetBuilderSDK::JobDependencyType::Fingerprint, sourceFile);
 descriptor.m_jobDependencyList.push_back(jobDependency);
 response.m_createJobOutputs.push_back(descriptor);
 }
```

**Note**
Should Asset Processor detect a cyclic job dependency, it puts up a warning and then runs the first job to clear the blockage for the rest.

## Live Reloading and VFS

### Live Reloading and VFS

On PC, live reloading does without a virtual file system (VFS), since the PC running the game is presumably the one running the Asset Processor too.

Off PC, VFS becomes a requirement for live reloading, because otherwise assets would have to be pushed onto the game device with each reload, dragging in platform-specific costs and divergent asset pipelines. VFS gives every platform the same behavior through one workflow. For debugging, you can also turn VFS on for a PC and aim it at a remote Asset Processor to serve assets.

VFS is turned on through the `bootstrap.cfg` configuration file.

Game runtimes and all tools can talk to the Asset Processor over straightforward interfaces. That communication covers:
+ Being told when an asset has been built or has changed, so it can be reloaded where that's feasible.
+ Requesting that an asset compile right away, with the call held open until processing wraps up.
+ Requesting an asset's status, with the call held open until the answer is known.
+ Looking up where an asset's source file lives, given its asset ID.
+ Looking up the target asset ID, given a source file's name and path.

Not every asset type can live reload. When you're developing new asset types, keep these guidelines in mind:
+ As an asset loads, be ready to swap in a temporary asset while the real one compiles.
+ Should an asset turn up missing, query its status from the Asset Processor. That reveals whether it's genuinely gone or simply queued for processing, and the query also bumps the asset to the front of the queue.
+ If your asset is essential and can't live reload, fire off the blocking synchronous build request so it compiles right away. That promotes the asset ahead of the rest in the queue and holds the call open until compilation finishes.
+ When an asset comes back missing, hang onto the name that was originally requested.
+ Connect to the notification bus so you learn when assets change, then reload them as that happens.

## Debugging Asset Processor

### Debugging Asset Processor

Lean on the following options to help track down Asset Processor problems.

**Topics**
+ [Viewing Asset Processor Log Files](#asset-processor-log-files)
+ [Restarting Asset Processor](#restart-asset-processor)
+ [Using Asset Builder](#using-asset-builder)
+ [Using the Microsoft Child Process Debugging Power Tool](#debug-with-visual-studio-child-process-add-on)
+ [Debug Asset Builders from Asset Processor](#debug-asset-builders-running-from-asset-processor)
+ [Clearing the Cache](#clearing-asset-processor-cache)

### Viewing Asset Processor Log Files

You can read the logs for Asset Processor's internal operations. When Asset Processor isn't processing or behaving as it should, those logs give you what you need to debug it. Logs for the processing of individual assets aren't part of this.

**To view the Asset Processor log files**

1. From Asset Processor, choose **Logs**.

1. In the **Logs** section, you can view the following:
   + **Status** – The date and time stamp of the log
   + **Source** – Where the log came from (for example, Asset Processor)
   + **Message** – The description of the log
**Example**

1. To build another log report, click **Add**.

1. In the **Create New Logging Tab**, you can set the following:
   + **Filter name** – Enter the name of your filter (for example, *All logs*).
   + **Text filter (optional)** – Enter text to filter the log results.
   + **Show messages** – Displays messages about each log.
   + **Show warnings** – Displays logs that have warnings.
   + **Show errors** – Displays logs that have errors.
   + **Show debug** – Displays logs that have debug issues.

1. Click **OK**. Your log report shows up as another tab in Asset Processor.

1. Click **Copy all** to copy the raw logs, then paste them into a text file.

1. Click **Open log files** as well to open the `lumberyard_version\dev\Bin64vc141\logs\JobLogs` directory.

1. Using a text editor, open the `example.log` file.

### Restarting Asset Processor

You're free to restart Lumberyard Editor along with Asset Processor. Just make sure only a single instance of Asset Processor ever runs at once.

**To restart Asset Processor**

1. Close Lumberyard Editor.

1. From the Windows taskbar, right-click Asset Processor and choose **Quit**, or press **Ctrl+Q**.

1. Restart the project or branch you're working on. Asset Processor starts on its own.

### Using Asset Builder

Asset Builder gives you another route for debugging Asset Processor. It's a standalone AzToolsFramework application that runs BuilderSDK modules on their own. Run AssetBuilder in debug mode to develop new builder features; in that mode, Asset Builder spins up a test job or processes jobs for the files you name.

**Note**
Asset Processor has to be running before you can issue a `-debug` command.

**To debug Asset Processor using Asset Builder**

1. Head to the `lumberyard_version\dev\Bin64vc141` directory.

1. At a command line prompt, enter the following command to list the possible options.

```
   AssetBuilder.exe -help
   ```

1. You can use the following debug options.
****
[See the AWS documentation website for more details]

**Example**
To debug a specified file, run the following command.

```
AssetBuilder.exe -debug Objects\Tutorials\Fbx\shapes.fbx
```

**Example**
To create a job without processing a specified file, run the following command.

```
AssetBuilder.exe -debug_create "Objects\Tutorials\Fbx\shapes.fbx" -module "C:\lumbeyard_version\dev\Bin64vc141.Debug\Builders\ExampleBuilder.dll" -output "C:\lumbeyard_version\dev\Logs\Shapes\"
```

**Example**
To process without creating a job for a specified file, run the following command.

```
AssetBuilder.exe -debug_process "Objects\Tutorials\Fbx\shapes.fbx"
```

### Using the Microsoft Child Process Debugging Power Tool

This tool attaches the debugger to spawned child processes automatically.

**To use the Microsoft Child Process Debugging Power Tool**

1. Go to the [download] page and click **Download**.

1. Install the tool for Visual Studio.

1. From Visual Studio, start `AssetProcessor.exe`. Breakpoints in Asset Builders behave as usual.

### Debug Asset Builders from Asset Processor

Follow this procedure to debug in either of these situations:
+ Chasing down sporadic failures that resist reproduction in one `-debug` run of Asset Builder
+ Chasing down failures that surface only across several process-job requests

**To debug Asset Builders from Asset Processor**

1. Head to the `lumberyard_version\dev` directory.

1. Using a text editor, open the `AssetProcessorPlatformConfig.ini` file and set `maxjobs=1`. That caps Asset Processor at one job at a time.

1. Run Asset Processor so it spawns the Asset Builder process.

1. To debug, attach to `AssetBuilder.exe` in Visual Studio. There's only one Asset Builder.

After this, the next time you change your source file, `AssetBuilder.exe` builds that asset.

**Tip**
You're free to spawn several `AssetBuilder.exe` instances and attach each to Visual Studio.

### Clearing the Cache

If you're a game artist hitting trouble with Asset Processor, a corrupt cache could be behind it. When that's the case, delete your `Cache` directory. With the cache gone, restart Asset Processor and it rebuilds all your assets.

**Note**
If your work is engineering fresh BuilderSDK-based builders, holding off on deleting the cache is the recommended course.

**To delete the Asset Processor cache**

1. Quit Asset Processor.

1. Head to the `lumberyard_version/dev/Bin` directory.

1. Delete the `Cache` directory.

1. Restart Asset Processor to rebuild all assets.

## Enabling Asset Processor's Faster Scanning Mode

### Enabling Asset Processor's Faster Scanning Mode

Asset Processor's **Faster Scanning Mode** trims Lumberyard's startup scan by skipping the check for cache changes that happened while Asset Processor was shut down. That can save you time whenever a project has plenty of assets to process.

**Faster Scanning Mode** is on out of the box. You can flip it on or off at any moment without restarting the Asset Processor, even mid-scan, and Asset Processor keeps your choice from one session to the next.

**To disable Faster Scanning Mode**

1. Open [Asset Processor](asset-pipeline-processor.md).

1. Choose **Tools** and clear **Faster Scanning Mode**.

**To perform a full scan**
+ Click **Start Scan**. That kicks off a full scan right away, hunting for files absent from the cache and rebuilding the source files that need it.

The batch version of Asset Processor also takes a command line switch for **Faster Scanning Mode**.

```
AssetProcessorBatch.exe --zeroAnalysisMode
```

With the feature turned on, you can also rely on console-mode `stdout` or open GUI log windows that show how well **Faster Scanning Mode** is doing. The output message reports how many files needed full analysis out of the total file count.

**Example**

```
~~Debug~~5303 files reported from scanner.  2903 unchanged files skipped, 2400 files processed
```

For more information, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

### Performing a Full Scan

Choose a full scan and Asset Processor carries out the steps below. The low-cost ones each eat up under 1% of the total time.
+ (Low) Works out which builders own the job of building a given file, inspecting the builder patterns (like `*.tif` or `*.fbx`) registered at startup.
+ (Low) Pulls the file's record from the database to recall how it fared on the prior pass.
+ (Low) Sets the freshly computed job fingerprints against the jobs emitted before to spot any change.
+ (Moderate) Produces a job fingerprint folding in the modtimes of source files and their dependencies plus the versions of the builders in play.
+ (High) Walks the cache directory to confirm that each product emitted for this source file last time is still there.
+ (Very high) Hands the file off to its registered builders so they can queue up jobs.

When everything in the list below holds for a source file turned up by the scan, that file can be left out of reanalysis.
+ On disk, the source file is unchanged, carrying the same modtime it had before.
+ On disk, the files this source depends on are likewise unchanged, with their earlier modtimes intact.
+ Last time around, the builders tied to this source file finished it cleanly, with no failures or errors.
+ The builders tied to this source file picked up neither a new version nor a new analysis fingerprint.
+ No newly added builders are eligible to act on this source file.
+ No builder that once could have handled this source file has since been taken out of the enabled set.
+ No builder has altered which source files it covers.

Asset Processor opens the scan with a check made up of the following steps, every one of them cheap.
+ (Very low) Gathers modtime data for each file it scans as Asset Processor starts up.
+ (Very low) Determines, by comparing against prior data, whether the source file at hand saw any builder version change or analysis-fingerprint change.
+ (Very low) Sets the file's modtime against the time recorded for it earlier in the database.
+ (Low) Reads the database files table for a roster of every file and its modtime from past runs.
+ (Low) Reads the database sources table for a roster of every source asset and its builder-fingerprint signature.

If any one of these checks comes back false, that source flows through the normal, unaltered analysis pipeline. Put differently, **Faster Scanning Mode** changes nothing about the analysis itself.

## Intermediate JSON Data Format

### Intermediate JSON Data Format

****

| --- |
| AZ Code Generator is in preview release and is subject to change. |

The intermediate data format that the Jinja2 custom templates consume is shown, as JSON, below.

```
{
    "meta": {
        "path": "<Path/To/Code/Generator/Input/File.ext>"
    },
    "objects": [
        {
            "name": "<Name of class/struct>",
            "qualified_name": "<Fully qualified name of class or struct>",
            "fields": [
                {
                    "type": "<member variable type>",
                    "canonical_type": "<member variable canonical type>",
                    "name": "<member variable name>",
                    "qualified_name": "<fully qualified member variable name>",
                    "annotations": {
                        "<annotation name>": {
                            "<annotation variable name>": "<annotation variable value (can be empty string)>",
                            ...
                        },
                        ...
                    }
                },
                ...
            ],
            "traits": {
                "isAbstract": <true if abstract class, false if concrete>,
                "isPOD": <true of plain old data type; otherwise, false>,
                "isPolymorphic": <true if polymorphic type; otherwise, false>
            },
            "bases" : [
                {
                    "name" : "<Base Class Name>",
                    "qualified_name" : "<Fully qualified name of base class>"
                },
                ...
            ],
            "meta": {
                "path": "<Path/To/File/Containing/This/Object.ext>"
            },
            "type": <"class" or "struct">,
            "annotations": {
                "<annotation name>": {
                    "<annotation variable name>": "<annotation variable value (can be empty string)>",
                    ...
                },
                ...
            },
            "methods": [
                {
                    "name" : "<method_name>",
                    "qualified_name": "<Fully qualified name of method>",
                    "is_virtual": <true if virtual method; otherwise, false>,
                    "annotations": {
                        "<annotation name>": {
                            "<annotation variable name>": "<annotation variable value (can be empty string)>",
                            ...
                        },
                    "access": "<Access level of method, one of: public, private, protected>",
                    "params" : [
                        {
                            "type" : "<parameter type>",
                            "canonical_type" : "<parameter canonical type>",
                            "name" : "<parameter name>"
                        },
                        ...
                    ],
                    "uses_override": <true if override keyword is present; otherwise, false>,
                    "return_type": "<return type of method>"
                },
                ...
            ]
        },
        ...
    ]
}
```
