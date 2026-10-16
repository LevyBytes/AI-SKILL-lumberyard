# Creating A Custom Asset Builder

<a id="source-declaring-asset-dependencies"></a> <a id="source-source-file-uuids-versus-paths"></a> <a id="source-c-optional-declare-job-dependencies"></a> <a id="source-types-of-job-dependencies"></a> <a id="source-declare-job-dependencies"></a> <a id="source-d-optional-handle-platform-specific-cases"></a> <a id="source-e-implement-the-callback-for-processjobfunction"></a>

Declare dependencies by adding them, inside your builder class's `CreateJobsFunction` callback, to `m_sourceFileDependencyList` on the `CreateJobsResponse` structure.

Bear these points in mind:
+ Declaring a dependency for a source file says, in effect, that its output shifts whenever the files it leans on shift. Let any of those source dependency files change, and Asset Processor reruns the `CreateJobsFunction` and `ProcessJobsFunction` callbacks against the dependent files so they rebuild.
+ Source file dependencies are walked recursively by Asset Processor on their own. When the downstream source files emit their own dependencies once queried, there's no need for you to traverse the whole dependency tree yourself. Just emit your local dependencies for each node, and Asset Processor handles the remainder.
+ Metafiles such as `*.assetinfo` files are special cases that already trigger an automatic rebuild of your asset, so don't bother listing them as dependencies.

#### Source File UUIDs versus Paths

Inside the `SourceFileDependency` structure you'll find `m_sourceFileDependencyPath` and `m_sourceFileDependencyUUID`. Your builder class fills in exactly one of those two fields.

Bear these points in mind:
+ When the `CreateJobs` method already knows the UUID of the file to register as a dependency, the builder can just populate the `m_sourceFileDependencyUUID` field. If not, the builder has to hand over the right source dependency file path for the `m_sourceFileDependencyPathfield`.
+ The `m_sourceDependencyType` value marks one of two kinds of path dependency: `Absolute` and `Wildcard`. An `Absolute` dependency acts only on files whose path is an exact match. A `Wildcard` dependency lets you put `*` and `%` characters into an asset path, each standing in for any number of characters. Since `Wildcard` can drive asset build times up, reach for it only when there's no alternative.
+ Both absolute and relative file paths work in the `m_sourceFileDependencyPath` field. Supply a relative path and the right overriding asset gets used, assuming one is there.
+ Where the builder hands a relative file path to the `m_sourceFileDependencyPath` field, that path has to be relative to one of the watched directories. Still, when the source and the source dependency file share a directory, the bare file name without a path will do.

For a worked example of adding dependencies within a `CreateJobsFunction` callback, see the `CustomAssetExampleBuilderWorker::CreateJobs()` function in the CustomAssetExample gem.

### C. (Optional) Declare Job Dependencies

Through the Asset Builder SDK you can state that your custom asset build hinges on another job that's registered with the Asset Processor. A job dependency rests either on the fingerprint of another job's changes or on that job finishing successfully.

#### Types of Job Dependencies

The `AssetBuilderSDK::JobDependencyType` value you pass to the `AssetBuilderSDK::JobDependency` constructor picks one of two job dependency kinds. That kind lands in the `m_type` member of the object you build. The two are:
+ `Fingerprint`: A `Fingerprint` dependency re-runs the job whenever the job it relies on is reprocessed and that job's artifacts change per its fingerprint definition. A fingerprint definition may fold in any data, yet the source file's state is always part of it — so every source file dependency is, in effect, also covered by a fingerprint dependency.
+ `Order`: An `Order` dependency runs the job each time the job it relies on finishes, whether or not any artifact or fingerprint actually changed. Because order dependencies cut into how much asset building can run in parallel, only add them where they're truly needed.

#### Declare Job Dependencies

You add job dependencies by attaching `JobDependency` objects to an existing `JobDescriptor` via its `m_jobDependencyList` member. As an example, here's how to put a `Fingerprint` dependency on the `test.example` source file for the `ExamplePlatform` platform, under the job key `Example Job`:

```
AssetBuilderSDK::JobDescriptor descriptor;
descriptor.m_jobKey = "Example Job"; // Key for matching dependent jobs
descriptor.SetPlatformIdentifier("ExamplePlatform"); // Platform identifier for matching dependent jobs

AssetBuilderSDK::SourceFileDependency sourceFile;
sourceFile.m_sourceFileDependencyPath = "test.example"; // Source file processed by dependent jobs

AssetBuilderSDK::JobDependency jobDependency(
    descriptor.m_jobKey,
    "ExamplePlatform",
    AssetBuilderSDK::JobDependencyType::Fingerprint,
    sourceFile
);
descriptor.m_jobDependencyList.push_back(jobDependency);

response.m_createJobOutputs.push_back(descriptor);
```

### D. (Optional) Handle Platform-Specific Cases

For work tied to the enabled platforms, `CreateJobsRequest` hands you helper functions. They come in handy when you're assembling the output `JobDescriptor` aimed at one specific enabled platform.

For more on how platforms get declared, turned on, or turned off, see [Configuring the Asset Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring.md).

Here are the functions the Asset Builder SDK provides. The source lives at `lumberyard_version\dev\Code\Tools\AssetProcessor\AssetBuilderSDK\AssetBuilderSDK\AssetBuilderSDK.*`
+ `HasPlatform(const char* platformIdentifier)` – Reports, for the platform identifier you give, whether that platform is enabled on this `CreateJobsRequest`. The identifier is data driven and set by the user — typically a string spelling out the platform name (such as "pc" or "osx").
+ `HasPlatformWithTag(const char* platformTag)` – Reports, for the platform tag you give, whether Lumberyard has any platform enabled on the `CreateJobRequest` that carries that tag. Tags are data driven and user set, and they usually flag features that span more than one platform (such as "mobile" or "console").

### E. Implement the Callback for ProcessJobFunction

Whenever it has a job ready for your builder class to start on, Asset Processor invokes the `ProcessJobFunction` callback. Inside that callback, your code should:

1. Work over the source file, keeping all activity inside the temporary directory.

1. Produce a minimum of one product file in the temporary directory.

1. Hand the product files off to `ProcessJobResponse`.

1. Hand back a success value through `ProcessJobResponse`.

Bear these points in mind:
+ Since the callback runs on a worker thread, don't spin up threads to carry out work in your builder class.
+ Steer clear of touching other threads while the callback runs. The `JobDescriptor` arriving in the callback is the very `JobDescriptor` your builder class assembled back in the `CreateJobsFunction` callback.
+ While the callback runs, confine all file creation, edits, and writes to the temporary directory. That directory is yours to use however you like — for intermediate files and for the finished products alike.
+ Once your job finishes, Asset Processor moves your registered products into the asset cache. Never write to that cache yourself.

For a worked `ProcessJobFunction` callback, look at the `CustomAssetExample::ExampleBuilderWorker::ProcessJob()` function in the CustomAssetExample gem, inside the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder\CustomAssetExampleBuilderWorker.cpp` file.


Prerequisites: [owning Creating A Custom Asset Builder context](builder-resources.md).
