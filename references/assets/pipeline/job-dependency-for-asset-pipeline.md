# Job Dependency for Asset Pipeline: Job Dependency for Asset Pipeline

<a id="source-job-dependency-for-asset-pipeline"></a> <a id="source-job-dependency-for-asset-pipeline-1"></a>

Set up dependencies between assets so the Asset Pipeline works through them in the right sequence.

Within the Asset Pipeline, you build asset builders by way of the Asset Builder SDK. Taking the source files for your custom asset types, that SDK produces game-ready files, and it runs as its own executable, separate from Asset Processor. For more information about the Asset Builder SDK, see [Creating a Custom Asset Builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md).

For every asset builder registered against a particular source asset type:

1. The `CreateJobs` operation runs first; this is where you get to declare job dependencies.

1. The `ProcessJob` operation runs next; this is where your source files become game-ready assets.

A job's unique identity is a tuple made up of these parts:
+ **Job key** – Whatever key the builder hands back for that kind of job from inside its own `CreateJobs` function.
+ **Platform** – The job's platform identifier, usually matching the platform the job runs on.
+ **Source file** – The source file the job acts upon.

Lean on the job dependency feature to declare dependencies between jobs and tell Asset Processor to reprocess jobs under these conditions:

1. When another job's fingerprint changes. This is called a *fingerprint job dependency*.

1. When another job finishes processing. This is called *order job dependency*.

**Example 1: Fingerprint Job Dependency**
With a fingerprint job dependency, Asset Processor has to reprocess the job whenever some other job's fingerprint changes. You're free to declare as many fingerprint job dependencies as you need.
Give **Job A** a fingerprint dependency on **Job B**. Then, should **Job B**'s fingerprint shift, Asset Processor must reprocess **Job A**.

**Example 2: Order Job Dependency**
With an order job dependency, Asset Processor runs the job only once every order-dependency job it names has been processed. Here too you can declare any number of order job dependencies.
Suppose **Job A** carries an order job dependency on **Job B**. That forces Asset Processor to handle **Job B** first and **Job A** afterward.

**Example**
Say you want a builder that works on the output of the image compilation set for `example.tif` on the `pc` platform. In that case, look up that job's job key (for instance, "RC Image") and declare a dependency like this: `("RC Image," "pc", "example.tif")`

```
enum class JobDependencyType : AZ::u32
    {
        //!  Asset Processor should process the dependent job, if there is a change to the fingerprint of the job that it depends on.
        Fingerprint,
 
        //! The dependent job should only run after Asset Processor processes the job it depends on.
        Order,
    };
 
//! Job dependency information that the builder will send to Asset Processor.
    struct JobDependency
    {
        AZ_CLASS_ALLOCATOR(JobDependency, AZ::SystemAllocator, 0);
        AZ_TYPE_INFO(JobDependency, "{93A9D915-8C9E-4588-8D86-578C01EEA388}");
 
        SourceFileDependency m_sourceFile;
        AZStd::string m_jobKey;
        AZStd::string m_platformIdentifier;
        JobDependencyType m_type;
 
        JobDependency() = default;
 
        JobDependency(const AZStd::string& jobKey, const AZStd::string& platformIdentifier, const JobDependencyType& type, const SourceFileDependency& sourceFile);
 
        static void Reflect(AZ::ReflectContext* context);
    };
```

For example code, see the CustomAssetExample gem. For source files related to builders, see the `lumberyard_version\dev\Gems\CustomAssetExample\Code\Source\CustomAssetExample\Builder\CustomAssetExampleBuilderWorker.cpp` file.

**Example**
The code sample below shows how to declare a job dependency from inside a builder.

```
for (const AssetBuilderSDK::PlatformInfo& platformInfo : request.m_enabledPlatforms)
 {
 AssetBuilderSDK::JobDescriptor descriptor;
 descriptor.m_jobKey = "Compile Example";
 descriptor.SetPlatformIdentifier(platformInfo.m_identifier.c_str());
 AssetBuilderSDK::SourceFileDependency sourceFile;
 sourceFile.m_sourceFileDependencyPath = "test.examplesource";
 // We are declaring a fingerprint job dependency for this job on any job of "test.examplesource" which has job key "Compile Example " for every enabled platforms
 AssetBuilderSDK::JobDependency jobDependency("Compile Example", platformInfo.m_identifier.c_str(), AssetBuilderSDK::JobDependencyType::Fingerprint, sourceFile);
 descriptor.m_jobDependencyList.push_back(jobDependency);
 response.m_createJobOutputs.push_back(descriptor);
 }
```

**Note**
Should Asset Processor detect a cyclic job dependency, it puts up a warning and then runs the first job to clear the blockage for the rest.
