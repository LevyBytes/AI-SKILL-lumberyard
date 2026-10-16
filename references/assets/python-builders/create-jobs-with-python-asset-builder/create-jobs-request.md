# Create jobs with Python Asset Builder: Create jobs with Python Asset Builder, CreateJobsRequest

<a id="source-create-jobs-with-python-asset-builder"></a> <a id="source-create-jobs-with-python-asset-builder-1"></a> <a id="source-createjobsrequest"></a>

When you set up a job with the Python Asset Builder, the `OnCreateJobsRequest` callback fires with a `CreateJobsRequest` packed into a tuple. Drawing on the data in that request, the callback returns a `CreateJobsResponse`.

**Contents**
+ [CreateJobsRequest](create-jobs-request.md)
+ [CreateJobsResponse](create-jobs-response.md)
+ [Example: Create jobs](job-descriptor-example.md)

### CreateJobsRequest

`CreateJobsRequest` supplies data for operations tied to the enabled platforms. That data goes into building the output `JobDescriptor` for each enabled platform. Inside `CreateJobsRequest` is the input job data that **Asset Processor** sends to the builder so it can create jobs.

**azlmbr.asset.builder.CreateJobsRequest**

```
class azlmbr.asset.builder.AssetBuilderDesc
- builderId (azlmbr.math.Uuid) The builder id to identify which builder will process this job request
- watchFolder (str) Contains the sub-folder that the source file came from, out of all the folders being watched by the asset processor
- sourceFile (str) The source file path that is relative to the watch folder (watchFolder)
- sourceFileUUID (azlmbr.math.Uuid) The source file's UUID; will be used for its Asset ID
- enabledPlatforms (list of azlmbr.asset.builder.PlatformInfo) Information about each platform the builder is expected to build
```

**PlatformInfo**

This structure names the platform that's been enabled for the project.

**azlmbr.asset.builder.PlatformInfo**

```
class azlmbr.asset.builder.PlatformInfo
- identifier (str) The ID of the platform such as 'pc' or 'ios'
- tags (set of string) The tags such as "console" or "tools" on that platform
```
