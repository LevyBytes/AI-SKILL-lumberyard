# Debugging Asset Processor: Using Asset Builder, Using the Microsoft Child Process Debugging Power Tool, Debug Asset Builders from Asset Processor

<a id="source-using-asset-builder"></a> <a id="source-using-the-microsoft-child-process-debugging-power-tool"></a> <a id="source-debug-asset-builders-from-asset-processor"></a>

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

   | Option | Description |
   | --- | --- |
   | `-debug` | Creates the jobs for the given file and runs them. |
   | `-debug_create` | Creates jobs for the given file without running them. |
   | `-debug_process` | Runs jobs for the given file without creating them. |
   | `-output` | Folder that receives the result. Without it, output goes to `Debug\filename` inside the builder's binary folder. |
   | `-input` | Required, with the given file, when debug mode is turned on through the `-task` option. |
   | `-tags` | Extra tags appended to the platform tag list, so the run reproduces the platform tags the source asset carries in the normal Asset Processor workflow. |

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


Prerequisites: [owning command, object or section context](viewing-asset-processor-log-files.md).
