# Process job with Python Asset Builder

<a id="source-process-job-with-python-asset-builder-register-a-python-asset-builder-recompute-static-shadows-recording-time-demos-"></a> <a id="source-overview"></a> <a id="source-process-job-with-python-asset-builder"></a> <a id="source-process-job-with-python-asset-builder-1"></a> <a id="source-processjobrequest"></a> <a id="source-processjobresponse"></a>

Once the builder has a job ready, **Asset Processor** invokes the callback that was registered for it. That callback reads the source asset, carries out every step inside the temporary directory, emits one or more product asset files, lists each of those products as a `JobProduct` within a `ProcessJobResponse`, and finishes by returning a success value on that same `ProcessJobResponse`.

**Contents**
+ [ProcessJobRequest](process-job-request.md)
+ [ProcessJobResponse](process-job-request.md)
+ [ProcessJobResponse ResultCode](process-job-response-result-code.md)
+ [JobProduct](process-job-response-result-code.md)
+ [ProductDependency](process-job-response-result-code.md)
+ [ProductPathDependency](process-job-response-result-code.md)
+ [ProductPathDependency Type](product-path-dependency-type.md)
+ [Example: Process](product-path-dependency-type.md)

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
