# Creating A Custom Asset Builder

<a id="source-creating-a-custom-asset-builder"></a> <a id="source-creating-a-custom-asset-builder-1"></a> <a id="source-builder-resources"></a> <a id="source-prerequisites"></a> <a id="source-asset-builders-inside-gems"></a> <a id="source-1-create-builder-classes"></a> <a id="source-a-implement-the-createjobsfunction-callback-function"></a> <a id="source-b-optional-declare-source-file-dependencies"></a>

With the Asset Builder SDK you can write an asset builder that turns source files of your own custom asset type into game-ready output. Here you'll see how to build one of your own, working from the example asset builder that ships with Lumberyard.

To build a builder for a custom asset type:

[1. Create Builder Classes](builder-resources.md) – Write one or more builder classes that handle building the asset. Each has to implement the right callbacks and deal with shutdown messages coming from Asset Processor.

[2. Create a Lifecycle Component](optional-declare-product-dependencies.md) – Write a lifecycle `AZ::Component` that registers all your builder classes. By way of that component, Asset Processor learns which asset builder belongs to which file.

[3. Tag Components for Builder Mode](optional-declare-product-dependencies.md) – Mark your lifecycle component, plus any supporting `AZ::Component` instances, with the `AssetBuilder` tag so they come up in builder mode.

[4. (Optional) Implement Message Logging](optional-implement-message-logging.md) – Lean on the `BuilderLog()` function and the usual `AZ_Trace` macros to record builder-related messages or errors.

In short, this topic walks through writing builder classes, registering the builder, tagging the components, and wiring up message logging for it.

### Builder Resources

The resources this topic relies on all ship with Lumberyard:
+ Lumberyard Asset Builder SDK – Use the Asset Builder SDK to construct custom asset processing tools. You'll find its source code here:

`lumberyard_version\dev\Code\Tools\AssetProcessor\AssetBuilderSDK\AssetBuilderSDK`
+ CustomAssetExample gem – Ships sample code for a custom asset builder. The gem's builder-related source sits here:

`lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder`

### Prerequisites

You'll get the most out of this topic if you already understand Lumberyard [Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-structure.md), [AZ::Modules](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-parts.md), and [AZ::Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-create-component.md). A short primer on asset builders within gems follows in the next section.

### Asset Builders Inside Gems

Two flavors of module live inside a gem:
+ A runtime module: `gem_name.dll`
+ A tools module: `gem_name.Editor.dll`

Inside these modules sit [system components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/az-module-system-components.md) along with tool components. At Lumberyard startup, an [AZ::ComponentApplication] brings up every system component required by the gems the project has enabled.

### 1. Create Builder Classes

Building an asset builder means writing at least one builder class. The steps below take you through creating one:

[A. Implement the CreateJobsFunction Callback Function](builder-resources.md)

[B. (Optional) Declare Source File Dependencies](builder-resources.md)

[ C. (Optional) Declare Job Dependencies ](declaring-asset-dependencies.md)

[D. (Optional) Handle Platform-Specific Cases](declaring-asset-dependencies.md)

[E. Implement the Callback for ProcessJobFunction](declaring-asset-dependencies.md)

[ F. (Optional) Declare Product Dependencies ](optional-declare-product-dependencies.md)

[ G. (Optional) Declare Product Path Dependencies ](optional-declare-product-dependencies.md)

[H. (Optional) Create a JobCancelListener](optional-declare-product-dependencies.md)

[I. Shut Down Properly](optional-declare-product-dependencies.md)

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
