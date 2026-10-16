# PythonAssetBuilderRequestBus: PythonBuilderNotificationBusHandler, Example: Register an asset builder

<a id="source-pythonbuildernotificationbushandler"></a> <a id="source-example-register-an-asset-builder"></a>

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


Prerequisites: [owning command, object or section context](asset-builder-pattern.md).
