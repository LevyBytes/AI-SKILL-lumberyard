# Asset Processor Interface: Filtering by Keyword and Status, Using a Row's Context Menu, Event Log Details, Event Log Line Details

<a id="source-filtering-by-keyword-and-status"></a> <a id="source-using-a-rows-context-menu"></a> <a id="source-event-log-details"></a> <a id="source-event-log-line-details"></a>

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


Prerequisites: [owning Asset Processor Interface context](jobs.md).
