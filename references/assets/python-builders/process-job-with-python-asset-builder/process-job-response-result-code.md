# Process job with Python Asset Builder: ProcessJobResponse ResultCode, JobProduct, ProductDependency, ProductPathDependency

<a id="source-processjobresponse-resultcode"></a> <a id="source-jobproduct"></a> <a id="source-productdependency"></a> <a id="source-productpathdependency"></a>

Beyond the plain 'Success' and 'Failure' values, the process job response result code distinguishes particular failure modes too, including a detected crash or trouble on the network.

**azlmbr.asset.builder.ProcessJobResponse ResultCode**

```
# When everything was processed correctly the job should return ProcessJobResponse_Success
azlmbr.asset.builder.ProcessJobResponse_Success
 
# If the job did not create ALL of the expected outputs it should return ProcessJobResponse_Failed
azlmbr.asset.builder.ProcessJobResponse_Failed
 
# If a tool or internal API returned an exception it should return ProcessJobResponse_Crashed
azlmbr.asset.builder.ProcessJobResponse_Crashed
 
# If the job detected a cancellation during processing it should return ProcessJobResponse_Cancelled
azlmbr.asset.builder.ProcessJobResponse_Cancelled
 
# If the job could not reach a remote service or resource it should return ProcessJobResponse_NetworkIssue
azlmbr.asset.builder.ProcessJobResponse_NetworkIssue
```

### JobProduct

When a source asset is processed successfully, the `ProcessJobResponse` returns one or more `JobProduct` entries through its `outputProducts` field.

`productSubID` gives each product file from this process job a stable, unique handle within the source asset. Any unsigned 32-bit integer works, so long as it tells apart the different outputs derived from one source. A builder whose source assets yield just a single product can simply use 0.

`productAssetType` corresponds to a C++ `AZ::Data::AssetData` type ID.

From Python, one route to the asset type ID is to query the `AssetCatalogRequestBus` with the asset's display name:

```
assetType = azlmbr.asset.AssetCatalogRequestBus(azlmbr.bus.Broadcast, 'GetAssetTypeByDisplayName', "Font")
print(f'Asset type {assetType}')
```

Setting `dependenciesHandled` tells **Asset Processor** that the builder has emitted every dependency it could for this source asset under this job product file. You may set it even when no product files are produced. Reserve a `True` value for cases where the builder really does emit its dependencies, or where the output product carries none. A `False` value makes **Asset Processor** raise a warning that dependencies went unhandled.

To build a `JobProduct`, you pass its constructor a product file name (relative to the source asset path), an asset type (Uuid), and a product sub-ID number.

**azlmbr.asset.builder.JobProduct**

```
class azlmbr.asset.builder.JobProduct
- productFileName (str) Relative or absolute product file path
- productAssetType (azlmbr.math.Uuid) The asset type ID this product file loads into the asset catalog
- productSubID (number) A stable product identifier
- productDependencies (list of ProductDependency) Product assets this source asset depends on
- pathDependencies (set of ProductPathDependency) Specifies dependencies by relative path to source assets
- dependenciesHandled (bool) Indicates that the builder has output all possible dependencies
+ JobProduct(productFileName:str, productAssetType:azlmbr.math.Uuid, productSubID:number) A constructor to set a job product
```

### ProductDependency

This is how the builder tells **Asset Processor** that one product asset relies on another product asset at load time.

**azlmbr.asset.builder.ProductDependency**

```
class azlmbr.asset.builder.ProductDependency
- dependencyId (azlmbr.math.Uuid) Asset ID of this product asset dependency
```

### ProductPathDependency

A `ProductPathDpendency` captures a dependency that the builder found on another product file, expressed relative to the source asset path. Where the source asset ID is knowable, prefer `productDependencies` instead so the product's dependencies are described by asset ID. Depending on product files rather than sources is the safer choice, since it keeps unintended dependencies from creeping in.

Whether the path refers to a source file or a product file is recorded in the `dependencyType` field.

**azlmbr.asset.builder.ProductPathDependency**

```
class azlmbr.asset.builder.ProductPathDependency
- dependencyPath (str) Relative path to the asset dependency
- dependencyType (azlmbr.asset.builder.ProductPathDependency Type) Indicates if the dependency path points to a source file or a product file
```


Prerequisites: [owning command, object or section context](process-job-request.md).
