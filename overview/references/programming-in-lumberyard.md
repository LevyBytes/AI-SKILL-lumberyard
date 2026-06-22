# Programming In Lumberyard, Python Asset Builder Gem, Create Or Modify A Bootstrap Script, Create Jobs With Python Asset Builder ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Programming in Lumberyard; Python Asset Builder gem; Create or modify a bootstrap script; Create jobs with Python Asset Builder; Process custom assets with Python Asset Builder.

## Programming in Lumberyard

### Programming in Lumberyard

### Programming with Lumberyard

Get familiar with the game development APIs and integrations that come with Lumberyard (and that target it). Covered here: the EBus messaging infrastructure that lets game systems talk to one another in-game, managing and debugging memory, building on and tailoring the Lumberyard editor and its tools, networking, localization, and Twitch integration.

The topics here are aimed at game developers already comfortable with C++ programming and the usual game design patterns.

**In this section:**

| Topic Area | Description |
| --- | --- |
| [Systems APIs](systems-intro.md) | Learn about the AZ C++ APIs used for console variables, event notifications, and simple pub/sub messaging within your game project. Note: These systems APIs were introduced with Lumberyard 1.24 and focus on a simplified model for in-game messaging and events. |
| [Event Bus](ebus-intro.md) (EBus) | Learn about EBus, the messaging infrastructure for notifications and messaging. |
| [AZ Code Generator](az-code-gen-intro.md) | Learn about AZ Code Generator, a utility for generating source code (or any data or text) from specially tagged source code. |
| [Input](input-intro.md) | Documentation on incorporating different control devices and configurations for your Lumberyard game. |
| [Memory management](memory-allocators.md) | Learn how Lumberyard allocates and manages memory resources for games, as well as memory debugging and overrun detection. |
| [Profiling, testing, and debugging](testing-debugging-intro.md) | Learn about Lumberyard tools that are used for testing builds, profiling performance, and debugging various issues that may be encountered. |
| [UI 2.0](ui20.md) | Learn about extending the Lumberyard editor and tools user interface with UI 2.0 and Qt. Note: This documentation was introduced with Lumberyard 1.25, and will be updated with the full set of guidance for the next release. |
| [Networking](network-intro.md) | Learn about GridMate, Lumberyard's game networking infrastructure. Learn about how to synchronize game state across clients, manage bandwidth usage, provide data encryption over the wire, and integrate with Amazon GameLift (for multiplayer lobbies and matchmaking). |
| [Twitch integration](twitch-intro.md) | Learn how to incorporate Twitch into your Lumberyard game project. |
| [Cloud connected features](cloud-canvas-intro.md) | Learn about Cloud Canvas, a set of gems, scripting features, and resource groups that you can use with AWS Cloud Services and Lumberyard to create cloud-enabled games. |
| [Localization](localization-intro.md) | Learn how to create multiple-language, region-specific versions of your game using Lumberyard's localization system. |

## Python Asset Builder gem

### Python Asset Builder gem

**Python Asset Builder** lets you write Python scripts that handle custom assets coming out of content creation tools like Maya and Houdini, or any content tool whose file format you know.

For information on using **Python Asset Builder**, see [Process custom assets with Python Asset Builder](python-asset-builder-intro.md).

### Enable the Python Asset Builder gem

Turning on the Python Asset Builder gem goes like this:

1. Through [Project Configurator](configurator-projects.md), switch on the **Python Asset Builder** gem in your project.

1. Configure your project with the command below.

```
   lmbr_waf configure
   ```

1. Build your project with the command below.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more information on gems, see the [Gems system documentation](gems-system-gems.md).

## Create or modify a bootstrap script

### Create or modify a bootstrap script

Making your Python Asset Builder script reachable by the asset processing system means either adding a `bootstrap.py` file to the path or editing one that already exists. We suggest a spot relative to wherever your Python Asset Builder scripts live, such as one of these:
+ `lumberyard_version\dev\MyProject\Editor\Scripts\bootstrap.py`
+ `lumberyard_version\dev\Gems\MyGem\Editor\Scripts\bootstrap.py`

Register your Python Asset Builder by importing it in the `bootstrap.py` file.

```
import asset_builder_my_asset_type
```

The example above assumes the Python Asset Builder is called `asset_builder_my_asset_type.py` and sits in the same directory as the `bootstrap.py` file.

## Create jobs with Python Asset Builder

### Create jobs with Python Asset Builder

When you set up a job with the Python Asset Builder, the `OnCreateJobsRequest` callback fires with a `CreateJobsRequest` packed into a tuple. Drawing on the data in that request, the callback returns a `CreateJobsResponse`.

**Contents**
+ [CreateJobsRequest](#python-asset-builder-create-jobs-request)
+ [CreateJobsResponse](#python-asset-builder-create-jobs-response)
+ [Example: Create jobs](#python-asset-builder-create-jobs-example)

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

### CreateJobsResponse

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

## Process custom assets with Python Asset Builder

### Process custom assets with Python Asset Builder

Python Asset Builder lets you author Python scripts to process custom assets — those produced by content creation applications such as Maya, Houdini, or any other tool whose file format you know.

Using Python Asset Builder requires that you enable the [Python Asset Builder gem](python-asset-builder.md).

### Python Asset Builder terms

For a Python Asset Builder, both the input and output files are assets of one kind or another. The terms below are used throughout this documentation to tell the input and output of **Python Asset Builder** apart.

**Source asset file**
An input asset file — say, one produced by a content creation tool — that **Asset Processor** consumes, yielding source dependencies, build dependencies, and a *product asset file*.

**Product asset file**
An output asset file that Python Asset Builder generates and that a game launcher or Lumberyard Editor can then consume.

### Writing a Python Asset Builder

Building a Python Asset Builder takes four steps:
+ [Create or modify a bootstrap script](python-asset-builder-bootstrap.md) - Place a new Python Asset Builder script at a bootstrap location.
+ [Register a Python Asset Builder](python-asset-builder-register.md) - Add logic to the Python Asset Builder that registers an asset builder pattern along with handlers for creating and processing jobs.
+ [Create jobs with Python Asset Builder](python-asset-builder-create-job.md) - Write logic in the `CreateJobs` callback method that returns the job description for processing source asset files.
+ [Process job with Python Asset Builder](python-asset-builder-process-job.md) - Write logic for `ProcessJob` that generates product asset files and dependencies.
