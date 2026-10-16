# Create jobs with Python Asset Builder: CreateJobsResponse — class azlmbr.asset.builder.JobDescriptor, Example: Create jobs

<a id="source-example-create-jobs"></a>

```
class azlmbr.asset.builder.JobDescriptor
- jobParameters (JobParameterMap) Any builder specific parameters to pass to the Process Job Request
- additionalFingerprintInfo (str) Any additional info that should be taken into account during fingerprinting for this job
- jobKey (str) Job specific key, e.g. TIFF Job
- priority (int) Priority value for the jobs within the job queue
- checkExclusiveLock (bool) Attempt to get an exclusive lock file for before we process the job
- checkServer (bool) Check the server for the outputs of this job before we start processing the job
- jobDependencyList (list of azlmbr.asset.builder.JobDependency) This is required for jobs that want to declare job dependency on other jobs
- failOnError (bool) Reported errors, asserts, and exceptions will automatically cause the job to fail
+ set_platform_identifier(platformIdentifier:str) -> None; Sets platform identifier
+ get_platform_identifier() -> platformIdentifier:str; Gets platform identifier
```

**JobParameterMap**

`JobParameterMap` is a `Dictionary` mapping `Numbers` to `Strings`. This map structure carries parameters fed into a job for `ProcessJob` requests. You can optionally set these during the builder's create job function so they ride along to the `ProcessJobFunction`. Both key and value are arbitrary, and it's up to the builder how to make use of them.

**Example:**

```
jobParameterMap = {1 : "MyValue", 2 : "Another Value"}
```

**JobDependency**

Job dependency information that the builder passes along to **Asset Processor**.

**azlmbr.asset.builder.JobDependency**

```
class azlmbr.asset.builder.JobDependency
- sourceFile (azlmbr.asset.builder.SourceFileDependency) Source file dependency information that the builder will send to the asset processor
- jobKey (str) JobKey of the dependent job
- platformIdentifier (str) Platform Identifier of the dependent job
- type (azlmbr.asset.builder.JobDependency Type) Type of Job Dependency (order or fingerprint)
```

**JobDependency Type**

**azlmbr.asset.builder.JobDependency Type**

```
# This implies that the dependent job should get processed by Asset Processor, if the fingerprint of job it depends on changes.
azlmbr.asset.builder.JobDependency_Fingerprint
 
# This implies that the dependent job should only run after the job it depends on is processed by Asset Processor.
azlmbr.asset.builder.JobDependency_Order
 
# This is similar to Order where the dependent job should only run after all the jobs it depends on are processed by the Asset Processor.
# The difference is that here only those dependent jobs matter that have never been processed by Asset Processor.
# Also important to note is the fingerprint of the dependent jobs do not alter the fingerprint of the job. 
azlmbr.asset.builder.JobDependency_OrderOnce
```

### Example: Create jobs

The snippet below is a basic illustration of how the asset builder might spin up jobs once **Asset Processor** spots a new or modified source asset file in the watch folders matching the registered pattern.

```
# Creates a single job to compile for each platform
def on_create_jobs(args):
    # get the request from the 'args'
    request = args[0]
 
    # Create job descriptor for each platform
    jobDescriptorList = []
    for platformInfo in request.enabledPlatforms:
        jobDesc = azlmbr.asset.builder.JobDescriptor()
        jobDesc.jobKey = 'My New Asset Job'
        jobDesc.priority = 1
        jobDesc.set_platform_identifier(platformInfo.identifier)
        jobDescriptorList.append(jobDesc)
 
    response = azlmbr.asset.builder.CreateJobsResponse()
    response.result = azlmbr.asset.builder.CreateJobsResponse_ResultSuccess
    response.createJobOutputs = jobDescriptorList
    return response
```


Prerequisites: [owning command, object or section context](create-jobs-request.md), [full section setup and conditions](create-jobs-response.md).
