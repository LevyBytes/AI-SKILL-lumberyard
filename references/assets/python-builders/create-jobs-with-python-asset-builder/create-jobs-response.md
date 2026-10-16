# Create jobs with Python Asset Builder: CreateJobsResponse

<a id="source-createjobsresponse"></a>

What the callback returns dictates the work to be done for the source asset file. Usually the builder makes one job descriptor per source asset for every enabled platform.

**azlmbr.asset.builder.CreateJobsResponse**

```
class azlmbr.asset.builder.CreateJobsResponse
- result (azlmbr.asset.builder.CreateJobsResponse Return Code) The result code from the create jobs request
- sourceFileDependencyList (list of SourceFileDependency) This is required for source files that want to declare dependencies on other source files
- createJobOutputs (list of JobDescriptor) JobDescriptor is used by the builder to store job related information
```

**CreateJobsResultCode**

The result codes a `CreateJobs` request can return are these.

**azlmbr.asset.builder.CreateJobsResponse Return Code**

```
# Jobs failed to be created.
azlmbr.asset.builder.CreateJobsResponse_ResultFailed
 
# The builder is in the process of shutting down.
azlmbr.asset.builder.CreateJobsResponse_ResultShuttingDown
 
# Jobs were created successfully.
azlmbr.asset.builder.CreateJobsResponse_ResultSuccess
```

**SourceFileDependency**

This structure holds the source asset file dependency information the builder passes to **Asset Processor**.

The `sourceFileDependencyPath` field accepts either a path relative to the assets folder or an absolute path.

The `sourceFileDependencyUUID` field holds the source asset file UUID portion of the asset ID, minus the sub-id.

**Important**
There's no need for the builder to give **Asset Procesor** both `sourceFileDependencyUUID` and `sourceFileDependencyPath`. Either alone does the job.

**azlmbr.asset.builder.SourceFileDependency**

```
class azlmbr.asset.builder.SourceFileDependency
- sourceFileDependencyPath (str) Filepath on which the source file depends
- sourceFileDependencyUUID (azlmbr.math.Uuid) UUID of the file on which the source file depends
- sourceDependencyType (azlmbr.asset.builder.SourceFileDependency Type) Defaults to azlmbr.asset.builder.SourceFileDependency_Absolute
```

**SourceFileDependency Type**

**azlmbr.asset.builder.SourceFileDependency Type**

```
# Source file depends on other source file
azlmbr.asset.builder.SourceFileDependency_Absolute
 
# Allow wildcard matches using LIKE
azlmbr.asset.builder.SourceFileDependency_Wildcards
```

**JobDescriptor**

The builder uses `JobDescriptor` to keep job-related information.

The `priority` field is the job's standing within the job queue. A value below **0** means the job's priority is ignored. A value of **0** or above ranks the job by that number — higher value, higher priority.

**Note**
Critical and non-critical jobs get their priorities set independently.

The `checkExclusiveLock` field flags whether **Asset Processor** should check the source asset file for an exclusive lock ahead of processing the job. **Asset Processor** locks and unlocks the source asset file to make sure no other process has it open. That keeps some source asset files from being processed too soon — files opened for writing yet sitting at zero bytes past the modification threshold. It times out if **Asset Processor** can't secure an exclusive lock.

The `checkServer` field decides whether **Asset Processor** should check the server for this job's outputs before processing it locally. When **Asset Processor** runs in server mode, this also governs whether it stores this job's outputs on the server.

When the `failOnError` field is **True**, every reported error, assert, and exception makes the job fail, even where the result code is `ProcessJobResult_Success`.

The `setplatformidentifier` and `getplatformidentifier` methods set and read the job description's platform identifier, such as `pc` or `android`. That identifier is the platform's ID from the `PlatformInfo` struct.

**azlmbr.asset.builder.JobDescriptor**


Prerequisites: [owning command, object or section context](create-jobs-request.md).
