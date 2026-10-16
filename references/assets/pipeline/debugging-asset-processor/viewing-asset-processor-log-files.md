# Debugging Asset Processor: Debugging Asset Processor, Viewing Asset Processor Log Files, Restarting Asset Processor

<a id="source-debugging-asset-processor"></a> <a id="source-debugging-asset-processor-1"></a> <a id="source-viewing-asset-processor-log-files"></a> <a id="source-restarting-asset-processor"></a>

Lean on the following options to help track down Asset Processor problems.

**Topics**
+ [Viewing Asset Processor Log Files](viewing-asset-processor-log-files.md)
+ [Restarting Asset Processor](viewing-asset-processor-log-files.md)
+ [Using Asset Builder](using-asset-builder.md)
+ [Using the Microsoft Child Process Debugging Power Tool](using-asset-builder.md)
+ [Debug Asset Builders from Asset Processor](using-asset-builder.md)
+ [Clearing the Cache](clearing-the-cache.md)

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
