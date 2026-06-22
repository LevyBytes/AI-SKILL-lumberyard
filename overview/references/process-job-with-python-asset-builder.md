# Process Job With Python Asset Builder, Register A Python Asset Builder, Recompute Static Shadows, Recording Time Demos ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Process job with Python Asset Builder; Register a Python Asset Builder; Recompute Static Shadows; Recording Time Demos; Beach City Sample Project – Legacy.

## Process job with Python Asset Builder

### Process job with Python Asset Builder

Once the builder has a job ready, **Asset Processor** invokes the callback that was registered for it. That callback reads the source asset, carries out every step inside the temporary directory, emits one or more product asset files, lists each of those products as a `JobProduct` within a `ProcessJobResponse`, and finishes by returning a success value on that same `ProcessJobResponse`.

**Contents**
+ [ProcessJobRequest](#python-asset-builder-process-job-request)
+ [ProcessJobResponse](#python-asset-builder-process-job-response)
+ [ProcessJobResponse ResultCode](#python-asset-builder-process-job-response-result)
+ [JobProduct](#python-asset-builder-job-product)
+ [ProductDependency](#python-asset-builder-product-dependency)
+ [ProductPathDependency](#python-asset-builder-product-path-dependency)
+ [ProductPathDependency Type](#python-asset-builder-product-path-dependency-type)
+ [Example: Process](#python-asset-builder-process-job-example)

### ProcessJobRequest

Whatever `OnProcessJobRequest` receives is this object, which carries every piece of data the function needs to run the processing steps against a single source asset file.

The `jobDescription` field holds the job parameters that `OnCreateJobs` set up earlier for this particular job.

Use `tempDirPath` as the scratch directory where the builder lays down its intermediate work and the finished product asset files this job emits. Files written there are positioned relative to wherever the final product asset will eventually live in the cache and pak files.

`sourceFileUUID` serves double duty: it uniquely identifies the source asset file and also forms the leading portion of the Asset ID shared by every product this job emits. To tell those products apart, you rely on the `subId` carried in the `JobProduct` structure.

**azlmbr.asset.builder.ProcessJobRequest**

```
class azlmbr.asset.builder.ProcessJobRequest
- sourceFile (str) Relative source file name
- watchFolder (str) Watch folder for this source file
- fullPath (str) Full source file name
- builderGuid (azlmbr.math.Uuid) Builder id
- jobDescription (azlmbr.asset.builder.JobDescriptor) Job descriptor for this job created in OnCreateJobs
- tempDirPath (str) Temp directory that the builder should use to create job outputs for this job request
- platformInfo (azlmbr.asset.builder.PlatformInfo) The information about the platform that this job was emitted for
- sourceFileDependencyList (list of azlmbr.asset.builder.SourceFileDependency) Source file dependency information
- sourceFileUUID (azlmbr.math.Uuid) The UUID of the source file
- jobId (number) Job id for this job, this is also the address for the JobCancelListener
```

### ProcessJobResponse

The `OnProcessJobRequest` callback hands back an instance of this class to report how the job turned out. A `ProcessJobResponse` reports the job's outputs through the `outputProducts` field, supplies the result code, and lists any sources that should be reprocessed.

By default the `resultCode` field is set to `azlmbr.asset.builder.ProcessJobResponse_Failed`, so handing back a bare `ProcessJobResponse` signals failure.

Whatever products you list in `outputProducts` are the files copied into the project cache folder; leaving it empty likewise signals that the job failed.

Populating `sourcesToReprocess` forces a rebuild of the listed source assets — addressed by absolute path — because of what this job did. The builder makes that happen by bumping `fingerprints` within the `CreateJobs` of whichever builders handle those sources, much as you would when source dependencies shift.

**azlmbr.asset.builder.ProcessJobResponse**

```
class azlmbr.asset.builder.ProcessJobResponse
- resultCode (azlmbr.asset.builder.ProcessJobResponse ResultCode) baz
- outputProducts (list of azlmbr.asset.builder.JobProduct) List of job product files
- requiresSubIdGeneration (bool) Used to determine if legacy RC products need sub ids generated for them
- sourcesToReprocess (list of str) List of absolute source paths to trigger rebuilds
```

### ProcessJobResponse ResultCode

Beyond the plain 'Success' and 'Failure' values, the process job response result code distinguishes particular failure modes too, including a detected crash or trouble on the network.

**azlmbr.asset.builder.ProcessJobResponse ResultCode**

```
# When everything was processed correctly the job should return ProcessJobResponse_Success
azlmbr.asset.builder.ProcessJobResponse_Success

# If the job did not create ALL of the expected outputs it should return ProcessJobResponse_Failed
azlmbr.asset.builder.ProcessJobResponse_Failed

# If a tool or internal API returned an exception it should return ProcessJobResponse_Crashed
azlmbr.asset.builder.ProcessJobResponse_Crashed

# If the job detected a cancellation during processing it should return ProcessJobResponse_Cancelled
azlmbr.asset.builder.ProcessJobResponse_Cancelled

# If the job could not reach a remote service or resource it should return ProcessJobResponse_NetworkIssue
azlmbr.asset.builder.ProcessJobResponse_NetworkIssue
```

### JobProduct

When a source asset is processed successfully, the `ProcessJobResponse` returns one or more `JobProduct` entries through its `outputProducts` field.

`productSubID` gives each product file from this process job a stable, unique handle within the source asset. Any unsigned 32-bit integer works, so long as it tells apart the different outputs derived from one source. A builder whose source assets yield just a single product can simply use 0.

`productAssetType` corresponds to a C++ `AZ::Data::AssetData` type ID.

From Python, one route to the asset type ID is to query the `AssetCatalogRequestBus` with the asset's display name:

```
assetType = azlmbr.asset.AssetCatalogRequestBus(azlmbr.bus.Broadcast, 'GetAssetTypeByDisplayName', "Font")
print(f'Asset type {assetType}')
```

Setting `dependenciesHandled` tells **Asset Processor** that the builder has emitted every dependency it could for this source asset under this job product file. You may set it even when no product files are produced. Reserve a `True` value for cases where the builder really does emit its dependencies, or where the output product carries none. A `False` value makes **Asset Processor** raise a warning that dependencies went unhandled.

To build a `JobProduct`, you pass its constructor a product file name (relative to the source asset path), an asset type (Uuid), and a product sub-ID number.

**azlmbr.asset.builder.JobProduct**

```
class azlmbr.asset.builder.JobProduct
- productFileName (str) Relative or absolute product file path
- productAssetType (azlmbr.math.Uuid) The asset type ID this product file loads into the asset catalog
- productSubID (number) A stable product identifier
- productDependencies (list of ProductDependency) Product assets this source asset depends on
- pathDependencies (set of ProductPathDependency) Specifies dependencies by relative path to source assets
- dependenciesHandled (bool) Indicates that the builder has output all possible dependencies
+ JobProduct(productFileName:str, productAssetType:azlmbr.math.Uuid, productSubID:number) A constructor to set a job product
```

### ProductDependency

This is how the builder tells **Asset Processor** that one product asset relies on another product asset at load time.

**azlmbr.asset.builder.ProductDependency**

```
class azlmbr.asset.builder.ProductDependency
- dependencyId (azlmbr.math.Uuid) Asset ID of this product asset dependency
```

### ProductPathDependency

A `ProductPathDpendency` captures a dependency that the builder found on another product file, expressed relative to the source asset path. Where the source asset ID is knowable, prefer `productDependencies` instead so the product's dependencies are described by asset ID. Depending on product files rather than sources is the safer choice, since it keeps unintended dependencies from creeping in.

Whether the path refers to a source file or a product file is recorded in the `dependencyType` field.

**azlmbr.asset.builder.ProductPathDependency**

```
class azlmbr.asset.builder.ProductPathDependency
- dependencyPath (str) Relative path to the asset dependency
- dependencyType (azlmbr.asset.builder.ProductPathDependency Type) Indicates if the dependency path points to a source file or a product file
```

### ProductPathDependency Type

The `ProductPathDependency Type` tells the builder how the dependency path inside a `ProductPathDependency` should be treated. Naming a source file expands into dependencies on every product file that source generates. Wherever you can, lean on product files instead, since that keeps unintended dependencies out.

**azlmbr.asset.builder.ProductPathDependency Type**

```
# If the source asset depends on another product asset file the value should be SourceFile
azlmbr.asset.builder.ProductPathDependency_ProductFile

# If the source asset depends on another source asset the value should be ProductFile
azlmbr.asset.builder.ProductPathDependency_SourceFile
```

### Example: Process

What follows is a brief illustration of a job an asset builder might run once Asset Processor notices a new or modified source asset file within the watch folders matching its registered pattern.

```
# Using the incoming 'request' find the type of job via 'jobKey' to determine what to do
def on_process_job(args):
    try:
        # Get request information
        request = args[0]

# Prepare output folder
        basePath, _ = os.path.split(request.sourceFile)
        outputPath = os.path.join(request.tempDirPath, basePath)
        os.makedirs(outputPath)

# Write out a simple file
        productFileNameOnly = 'myfile.txt'
        filename = os.path.join(outputPath, productFileNameOnly)
        file = open(filename, "w+")
        file.write('some data')
        file.close()

# Prepare output entry data
        productOutputs = []
        basePath, sceneFile = os.path.split(request.sourceFile)
        assetProductName = os.path.join(basePath, productFileNameOnly)
        outputFilename = os.path.join(request.tempDirPath, assetinfoFilename)

# Create job product entry
        assetType = azlmbr.math.Uuid_CreateString('{F67CC648-EA51-464C-9F5E-4A9CE41A7F86}', 0)
        product = azlmbr.asset.builder.JobProduct(assetProductName, assetType, 0)
        product.dependenciesHandled = True
        productOutputs.append(product)

# Fill out response object
        response = azlmbr.asset.builder.ProcessJobResponse()
        response.outputProducts = productOutputs
        response.resultCode = azlmbr.asset.builder.ProcessJobResponse_Success
        return response
    except:
        # An exception should record a proper failure
        response = azlmbr.asset.builder.ProcessJobResponse()
        response.resultCode = azlmbr.asset.builder.ProcessJobResponse_Crashed
        return response
```

## Register a Python Asset Builder

### Register a Python Asset Builder

For an asset builder, a Python Asset Builder script has to register both a file pattern and a unique builder ID. Describe the builder itself through `azlmbr.asset.builder.AssetBuilderDesc`, and tie the script into the asset building process with `azlmbr.asset.builder.PythonAssetBuilderRequestBus`. Registration can key off a file-extension pattern like `*.myasset`, or off a folder-and-file regular expression such as `^[a-zA-Z]:\\MyAssets[\\\S|*\S]?.*$)`.

After the Python Asset Builder registers cleanly, a handler tied to its builder ID fields the asset builder events for creating and processing jobs. To wire up those callbacks, the script instantiates a `azlmbr.asset.builder.PythonBuilderNotificationBusHandler` at module scope.

**Contents**
+ [PythonAssetBuilderRequestBus](#python-asset-builder-request-bus)
+ [AssetBuilderPattern](#python-asset-builder-pattern)
+ [AssetBuilderDesc](#python-asset-builder-desc)
+ [PythonBuilderNotificationBusHandler](#python-asset-builder-notification-bus-handler)
+ [Example: Register an asset builder](#python-asset-builder-register-example)

### PythonAssetBuilderRequestBus

Acting as a singleton EBus, the PythonAssetBuilderRequestBus exposes the methods that turn on Python asset builders.

**azlmbr.asset.builder.PythonAssetBuilderRequestBus**

```
# Registers an asset builder using a builder descriptor.
# input: azlmbr.asset.builder.AssetBuilderDesc
# output: Outcome_bool
'RegisterAssetBuilder'

# Fetches the current executable folder.
# input: N/A
# output: Outcome_string
'GetExecutableFolder'
```

### AssetBuilderPattern

A structure named AssetBuilderPattern spells out which kind of pattern the system applies when watching for source asset files.

**azlmbr.asset.builder.AssetBuilderPattern**

```
class azlmbr.asset.builder.AssetBuilderPattern
 - type (azlmbr.asset.builder.AssetBuilderPattern Type) How to use the pattern to watch source assets
 - pattern (str) The file path pattern to use
```

**AssetBuilderPattern Type**

Two pattern types exist — *Wildcard* and *Regex* — and the choice tells the asset builder registration how the *pattern* field ought to be interpreted.

```
# The pattern is a file wildcard pattern (glob).
azlmbr.asset.builder.AssetBuilderPattern_Wildcard

# The pattern is a regular expression pattern.
azlmbr.asset.builder.AssetBuilderPattern_Regex
```

### AssetBuilderDesc

Through `AssetBuilderDesc`, you give **Asset Processor** the description it needs to fire callbacks for the *create jobs* event and the *process job* events whenever the patterns you register turn up in the source asset watching system.

A human-readable label lives in the *name* field, and it is what lets you trace how a given product asset was built.

Bump the *version* field whenever every source asset belonging to this builder ought to run through again — for instance, after you redefine what the product asset contains.

Provide `busId` as a `azlmbr.math.Uuid`, which you can generate just once via Python or another tool. Visual Studio's GUID tool works, or you can reach for Python 3:

**Create a UUID with Python 3**

```
> python
>>> import uuid
>>> uuid.uuid4()
UUID('639f403e-1b7e-4cfe-a250-90e6767247cb')
```

**azlmbr.asset.builder.AssetBuilderDesc**

```
class azlmbr.asset.builder.AssetBuilderDesc
 - busId (azlmbr.math.Uuid) The builder unique ID
 - name (str) The name of the Builder
 - patterns (list of AssetBuilderPattern) The collection of file patterns that the builder will use to determine if a file will be processed by that builder
 - version (number) Changing this version number will cause all your assets to be re-submitted to the builder for job creation and rebuilding
```

### PythonBuilderNotificationBusHandler

Python Asset Builder leans on the notification bus handler to call back into the Python script for asset building events — *create jobs* and *process job* — so it can work through source asset files. So that those callbacks remain live, the handler has to be declared in the global module scope.

**azlmbr.asset.builder.PythonBuilderNotificationBusHandler**

```
# Callback function type for creating jobs from job requests.
# input: tuple(azlmbr.asset.builder.CreateJobsRequest)
# output: azlmbr.asset.builder.CreateJobsResponse
'OnCreateJobsRequest'

# Callback function type for processing jobs from process job requests.
# input: azlmbr.asset.builder.ProcessJobRequest
# output: azlmbr.asset.builder.ProcessJobResponse
'OnProcessJobRequest'
```

### Example: Register an asset builder

The snippet below walks through registering an asset builder, with `on_create_jobs` and `on_process_job` left as stubs. For details on building and processing jobs, consult the topics that follow.

```
import azlmbr.asset
import azlmbr.asset.builder
import azlmbr.bus
import azlmbr.math

busId = azlmbr.math.Uuid_CreateString('{CF5C74D1-9ED4-4851-85B1-9B15090DBEC7}', 0)

def on_create_jobs(args):
    # TODO: create jobs logic.
    return azlmbr.asset.builder.CreateJobsResponse()

def on_process_job(args):
    # TODO: process job logic.
    return azlmbr.asset.builder.ProcessJobResponse()

# register asset builder
def register_asset_builder():
    assetPattern = azlmbr.asset.builder.AssetBuilderPattern()
    assetPattern.pattern = '*.newasset'
    assetPattern.type = azlmbr.asset.builder.AssetBuilderPattern_Wildcard

builderDescriptor = azlmbr.asset.builder.AssetBuilderDesc()
    builderDescriptor.name = "New Asset"
    builderDescriptor.patterns = [assetPattern]
    builderDescriptor.busId = busId
    builderDescriptor.version = 1

outcome = azlmbr.asset.builder.PythonAssetBuilderRequestBus(azlmbr.bus.Broadcast, 'RegisterAssetBuilder', builderDescriptor)
    if outcome.IsSuccess():
        # created the asset builder to hook into the notification bus
        h = azlmbr.asset.builder.PythonBuilderNotificationBusHandler()
        h.connect(busId)
        h.add_callback('OnCreateJobsRequest', on_create_jobs)
        h.add_callback('OnProcessJobRequest', on_process_job)
        return h

# the module global asset builder handler
handler = register_asset_builder()
```

## Recompute Static Shadows

### Recompute Static Shadows

Forces the cached shadow maps to be recalculated.

**Contents**
+ [Inputs](#recompute-static-shadows-node-inputs)
+ [Outputs](#recompute-static-shadows-node-outputs)

![[recompute static shadows, recomputestaticshadows]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Bounds | AABB | Specifies the area where shadow maps should be recomputed. |
| Next Cascade Scale | Number | Multiplier for scaling the bounding boxes for subsequent cached cascades. The bounding boxes are scaled versions of the preceding cascades. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Recording Time Demos

### Recording Time Demos

### Overview

Player input together with camera motion can be captured and replayed inside Lumberyard Editor.

**Note**
Certain player actions, vehicle movement among them, can't be recorded.

Working with the feature means entering game mode within Lumberyard Editor and recording from there. You enter game mode by pressing **Ctrl+G** once a level has finished loading, or by opening the level in pure-game mode.

The console and the `timedemo.log` file — found in the directory matching the level in use — both show output resembling this:

```
TimeDemo Run 131 Finished.
Play Time: 3.96s, Average FPS: 50.48
Min FPS: 0.63 at frame 117, Max FPS: 69.84 at frame 189
Average Tri/Sec: 14037316, Tri/Frame: 278071
Recorded/Played Tris ratio: 0.99
```

### Recording Controls

**Optional Title**

| Command | Keystroke | Console Commands |
| --- | --- | --- |
| Start Recording | Ctrl + PrintScreen | record |
| End Recording | Ctrl + Break | stoprecording |
| Start Playback | Shift + PrintScreen | demo |
| Stop Playback | Ctrl + Break | stopdemo |

### Related Console Variables
+ `stopdemo` – Halts a time demo that's currently playing.
+ `demo demoname` – Runs the time demo held in the named file.
+ `demo_fixed_timestep` – Sets how many updates occur each second.
+ `demo_panoramic` – Switches playback to a panoramic view.
+ `demo_restart_level N` – Reloads the level at the close of every loop. Possible values for *N*: 0 = Off; 1 = use quicksave on first playback; 2 = load level start.
+ `demo_ai` – Turns AI on or off for the duration of the demo.
+ `demo_savestats` – Writes out level stats once a loop ends.
+ `demo_max_frames` – Caps how many frames get saved.
+ `demo_screenshot_frame N` – Captures a screenshot of the named frame as the demo plays. Feed *N* a negative value and it grabs a screenshot every *N* frame.
+ `demo_quit` – Closes the game once the demo run wraps up.
+ `demo_noinfo` – Hides the information display while the demo plays.
+ `demo_scroll_pause` – Lets the **ScrollLock** key pause demo play and recording.
+ `demo_num_runs` – Sets how many times the demo loops.
+ `demo_profile` – Switches on demo profiling.
+ `demo_file` – Names the time demo file.

## Beach City Sample Project – Legacy

### Beach City Sample Project – Legacy

Bundled with the Beach City sample project is a set of no-cost assets you're free to reuse when building your own levels. Its purpose is to serve as a visual showcase rather than a playable demo, but nothing stops you from wiring up player controls yourself to turn it into something you can play.

**Note**
Lumberyard 1.9 and any earlier release will work with this package.

**To install the Beach City sample project**

1. Grab the `BeachCity.zip` package from [Lumberyard Previous Versions], then unpack it into your Lumberyard directory — for instance, `\Lumberyard\1.x.0.0`.

1. Launch the [**Lumberyard Setup Assistant**](lumberyard-launcher-using.md). From the **Summary** page, click **Project Configurator**.
**Note**
For the Beach City project to start up properly, the **Project Configurator** has to be opened through **Lumberyard Setup Assistant**. That route lets **Lumberyard Setup Assistant** move the SDKs it needs out of the `3rdParty` directory and into the `dev\BeachCity` directory.

1. Inside the Project Configurator, pick **BeachCity**.

1. Choose **Set as default**, then dismiss the **Project Configurator**.

1. Bring up **Lumberyard Setup Assistant** again. On the **Summary** page, click **Launch editor**.

Sample images from the Beach City sample project:

![[Image NOT FOUND]]

![[Image NOT FOUND]]
