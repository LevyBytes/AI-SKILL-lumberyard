# Creating A Custom Asset Builder

<a id="source-f-optional-declare-product-dependencies"></a> <a id="source-g-optional-declare-product-path-dependencies"></a> <a id="source-h-optional-create-a-jobcancellistener"></a> <a id="source-i-shut-down-properly"></a> <a id="source-2-create-a-lifecycle-component"></a> <a id="source-3-tag-components-for-builder-mode"></a> <a id="source-more-about-tagging"></a>

Product dependencies flag which product files a build needs at runtime. One such case is a mesh file that leans on a material. You can point to a product dependency by `AssetId`, by the source file's path, or by the product's path. This section covers adding them through `AssetId` references. For path-based ones, jump to the next step, [declare product path dependencies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-product-path-dependencies).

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


Prerequisites: [owning Creating A Custom Asset Builder context](builder-resources.md).
