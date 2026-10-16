# Asset Processor Interface

<a id="source-asset-processor-interface-compiling-shaders-for-release-builds-shader-compiler-proxy-using-image-naming-conventions-"></a> <a id="source-overview"></a> <a id="source-asset-processor-interface"></a> <a id="source-asset-processor-interface-1"></a> <a id="source-jobs"></a> <a id="source-asset-status"></a> <a id="source-status-column"></a>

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
