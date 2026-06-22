# Creating A Custom Asset Builder

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

### Creating a Custom Asset Builder

With the Asset Builder SDK you can write an asset builder that turns source files of your own custom asset type into game-ready output. Here you'll see how to build one of your own, working from the example asset builder that ships with Lumberyard.

To build a builder for a custom asset type:

[1. Create Builder Classes](#asset-builder-custom-create-builder-class) – Write one or more builder classes that handle building the asset. Each has to implement the right callbacks and deal with shutdown messages coming from Asset Processor.

[2. Create a Lifecycle Component](#asset-builder-custom-create-a-lifecycle-component) – Write a lifecycle `AZ::Component` that registers all your builder classes. By way of that component, Asset Processor learns which asset builder belongs to which file.

[3. Tag Components for Builder Mode](#asset-builder-custom-tag-components-for-builder-mode) – Mark your lifecycle component, plus any supporting `AZ::Component` instances, with the `AssetBuilder` tag so they come up in builder mode.

[4. (Optional) Implement Message Logging](#asset-builder-custom-optional-implement-message-logging) – Lean on the `BuilderLog()` function and the usual `AZ_Trace` macros to record builder-related messages or errors.

In short, this topic walks through writing builder classes, registering the builder, tagging the components, and wiring up message logging for it.

### Builder Resources

The resources this topic relies on all ship with Lumberyard:
+ Lumberyard Asset Builder SDK – Use the Asset Builder SDK to construct custom asset processing tools. You'll find its source code here:

`lumberyard_version\dev\Code\Tools\AssetProcessor\AssetBuilderSDK\AssetBuilderSDK`
+ CustomAssetExample gem – Ships sample code for a custom asset builder. The gem's builder-related source sits here:

`lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder`

### Prerequisites

You'll get the most out of this topic if you already understand Lumberyard [Gems](gems-system-structure.md), [AZ::Modules](az-module-parts.md), and [AZ::Components](component-entity-system-create-component.md). A short primer on asset builders within gems follows in the next section.

### Asset Builders Inside Gems

Two flavors of module live inside a gem:
+ A runtime module: `gem_name.dll`
+ A tools module: `gem_name.Editor.dll`

Inside these modules sit [system components](az-module-system-components.md) along with tool components. At Lumberyard startup, an [AZ::ComponentApplication] brings up every system component required by the gems the project has enabled.

### 1. Create Builder Classes

Building an asset builder means writing at least one builder class. The steps below take you through creating one:

[A. Implement the CreateJobsFunction Callback Function](#asset-builder-custom-create-builder-class-createjobs-callback)

[B. (Optional) Declare Source File Dependencies](#asset-builder-custom-create-builder-class-optional-declare-source-file-dependencies)

[ C. (Optional) Declare Job Dependencies ](#asset-builder-custom-create-builder-class-job-dependencies)

[D. (Optional) Handle Platform-Specific Cases](#asset-builder-custom-create-builder-class-platform-specific)

[E. Implement the Callback for ProcessJobFunction](#asset-builder-custom-create-builder-class-processjob-callback)

[ F. (Optional) Declare Product Dependencies ](#asset-builder-custom-create-builder-class-optional-declare-product-dependencies)

[ G. (Optional) Declare Product Path Dependencies ](#asset-builder-custom-create-builder-class-optional-product-path-dependencies)

[H. (Optional) Create a JobCancelListener](#asset-builder-custom-create-builder-class-optional-create-jobcancellistener)

[I. Shut Down Properly](#asset-builder-custom-create-builder-class-shut-down-properly)

Two callback functions are mandatory for every builder class: one tied to `CreateJobFunction` and one tied to `ProcessJobFunction`. Through these callbacks, Asset Processor talks to your builder class.

You'll find example builder class code in the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\Builder\CustomAssetExampleBuilderWorker.cpp` file.

### A. Implement the CreateJobsFunction Callback Function

Usually the right move is to assemble one `JobDescriptor` per processing job per enabled platform, then push that `JobDescriptor` onto the `CreateJobsResponse` list inside the `CreateJobsFunction` callback.

Bear these points in mind:
+ Lumberyard Editor will not finish starting until every `CreateJobFunction` callback returns, which guarantees that critical files get pulled in. Given that startup gate, keep the work your code does during the `CreateJobsFunction` callback as light as you can. Push the heavyweight processing into the `ProcessJobFunction` callback instead.
+ When you need extra configurability, drop arbitrary key–value pairs into the `JobDescriptor.m_jobParameters` field. Those pairs survive and travel onward to the `ProcessJobsFunction` callback. Anything you learn during the `CreateJobsFunction` callback can be stashed in these pairs and then handed as parameters to the `ProcessJobsFunction` callback.
+ When removing stale products, Asset Processor weighs the `JobDescriptor` you produce against whatever `JobDescriptors` came out of the previous pass. Two `JobDescriptors` are matched when their input source files, `PlatformInfo` value, and job key all line up.
+ There's no need to test whether a `JobDescriptor` you make will actually need later processing. Just generate every possible job on each pass for a given input asset on each enabled platform.

For a worked `CreateJobsFunction` callback, look at the `CustomAssetExample::ExampleBuilderWorker::CreateJobs()` function inside the CustomAssetExample gem.

### B. (Optional) Declare Source File Dependencies

The Asset Builder SDK lets a source file declare that it depends on other source files. Those other files can be any file sitting in the project directory or directories — they needn't be source files a builder consumes.

#### Declaring Asset Dependencies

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
descriptor.SetPlatformIdentifier("ExamplePlatform")); // Platform identifier for matching dependent jobs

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

For more on how platforms get declared, turned on, or turned off, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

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

### F. (Optional) Declare Product Dependencies

Product dependencies flag which product files a build needs at runtime. One such case is a mesh file that leans on a material. You can point to a product dependency by `AssetId`, by the source file's path, or by the product's path. This section covers adding them through `AssetId` references. For path-based ones, jump to the next step, [declare product path dependencies](#asset-builder-custom-create-builder-class-optional-product-path-dependencies).

`AssetId`-based product dependencies take the form of `ProductDependency` objects, and they may also carry a 64-bit field flag holding metadata. To give a `JobProduct` object its dependencies, add them onto the `JobProduct.m_dependencies` member. Should a job's dependencies carry dependencies of their own, the Asset Bundler resolves those correctly.

**Important**
Any product a custom builder turns out that's needed at runtime **must** be declared somewhere as a product dependency. The release packaging system leans on product dependencies to work out what belongs in the release build.

### G. (Optional) Declare Product Path Dependencies

When an `AssetId` isn't available to pin down a product dependency, fall back on either the source path or the product path to define it. Reach for the `AssetId` reference system whenever you can. Path-defined product dependencies exist mainly for legacy systems and third-party tools that don't mesh cleanly with the `AssetId` system.

Path dependencies take the form of `ProductPathDependency` objects. You build one from a `ProductPathDependencyType` plus the string holding the file's path. A path dependency may be absolute or relative. Source-folder files get the `ProductPathDependencyType::SourceFile` marking, whereas cached product files get `ProductPathDependencyType::ProductFile`.

A path may carry the `*` wildcard character, which stands in for any number of characters. Wildcards can cost you performance, since the Asset Processor has to weigh every file of the given `ProductPathDependencyType` to check for a match. On top of that, a wildcard dependency is never treated as resolved and gets re-evaluated on every Asset Processor run.

To give a `JobProduct` object its path dependencies, add them onto the `JobDescriptor.m_pathDependencies` member.

Whether a path dependency has been resolved can be checked by opening the sqlite database held in the cache and looking at its `ProductDependencies` table. Any unresolved dependency keeps its path in the `UnresolvedPath` field.

**Important**
Any product a custom builder turns out that's needed at runtime must be declared somewhere as a product dependency. The release packaging system leans on product dependencies to work out what belongs in the release build.

### H. (Optional) Create a JobCancelListener

Inside their `processJob` method, builder classes can call on the `JobCancelListener` function to watch for job cancellation requests. Your code ought to keep an ear out for those requests and, where it can, drop the work once one arrives. This listener is addressed by the job ID of whatever job sits in `processJobRequest`. Should you need extra processing — signaling a semaphore, say, or other threading work — derive from `JobCancelListener` and reimplement `Cancel()`.

For a simple `JobCancelListener` example, look at the `CustomAssetExample::ExampleBuilderWorker::ProcessJob()` function in the CustomAssetExample gem, inside the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder\CustomAssetExampleBuilderWorker.cpp` file.

### I. Shut Down Properly

When the time comes for your asset builder application to close, Asset Processor takes the address of the registered builder's `AZ::Uuid` and broadcasts a `Shutdown()` message over the `AssetBuilderSDK::AssetBuilderBus`. Your builder must then halt every task and pass control back to Asset Processor.

**Important**
If your builder fails to wind down quickly when Asset Processor stops and then starts again, the whole system can lock up. That shutdown message arrives on a thread distinct from the `ProcessJob()` thread.

### 2. Create a Lifecycle Component

This step has you write a lifecycle component whose `Activate()` function registers your builder class with Asset Processor.

For each builder class to be registered, your lifecycle component has to call the `AssetBuilderSDK::AssetBuilderBus` Event Bus (EBus). Once that registration is done, Asset Processor can send its requests on to the pair of registered callbacks living in your builder class.

For a worked lifecycle component, see the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\Builder\CustomAssetExampleBuilderComponent.cpp` file.

### 3. Tag Components for Builder Mode

Here you tag your lifecycle component together with every system component that has to be live for your builder worker's `ProcessJobs` and `CreateJobs` functions to run. The components you tag can be whatever ones help process your asset type — for instance, you might tag a component holding an EBus handler implementation that loads your asset type.

To flag a component as required in builder mode, drop an `AZ::Edit::Attributes::SystemComponentTags` attribute into each component's `Reflect()` function, on its `AZ::SerializeContext`. Any component you tag as `AssetBuilderSDK::ComponentTags::AssetBuilder` gets created and activated by the Asset Builder.

**Example**
What follows comes from the lifecycle component of the CustomAssetExample gem — its `CustomAssetExample::ExampleBuilderComponent::Reflect()` function.

```
// Perform static reflection or type registration here of any types that you need the serializer to know about
    void ExampleBuilderComponent::Reflect(AZ::ReflectContext* context)
    {
        if (AZ::SerializeContext* serialize = azrtti_cast<AZ::SerializeContext*>(context))
        {
            serialize->Class<ExampleBuilderComponent, AZ::Component>()
                ->Version(0)
                ->Attribute(AZ::Edit::Attributes::SystemComponentTags, AZStd::vector<AZ::Crc32>({ AssetBuilderSDK::ComponentTags::AssetBuilder }))
            ;
        }
    }
```

The `AZ::Edit::Attributes::SystemComponentTags` attribute accepts a lone `AZ::Crc32` value or a vector of them. A vector is what the example uses, which makes tacking on more tags later in development easier.

For the source code, see the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder\CustomAssetExampleBuilderComponent.cpp` file.

### More About Tagging

Plenty of system components hold logic and startup machinery that can work against asset builds. Components that simulate physics, draw GUIs, or try to grab device or network contexts, for instance, can drag down asset builder performance. That's why Lumberyard's Asset Processor pulls in the same gem set that Lumberyard Editor loads from the `lumberyard_version\dev\project_name\Config\Editor.xml` file, yet brings up only the components tagged as required in builder mode. Activating tagged components selectively also lets any number of builder and non-builder components sit side by side inside one gem.

### 4. (Optional) Implement Message Logging

When you want to log builder registration from your lifecycle component, use this syntax:

```
BuilderLog(AZ::Uuid builderId, const char* message, ...)
```

`BuilderLog` writes messages at the application level. For logging messages specific to a job from inside the builder classes, fall back on the standard `AZ_Trace` macros — like these — within your builder class's function callbacks:

```
AZ_TracePrintf(window, msg)
AZ_Warning(...)
AZ_Error(...)
AZ_Assert(...)
```

That way your messages end up in the job's log file and surface in Asset Processor's log view for that particular job.

### Logging Resources

To get the `BuilderLog` source code, see `lumberyard_version\dev\Code\Tools\AssetProcessor\AssetBuilderSDK\AssetBuilderSDK\AssetBuilderSDK.*`.

For the trace-related source code, see `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Debug\Trace.*`.
