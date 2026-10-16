# Process job with Python Asset Builder: ProductPathDependency Type, Example: Process

<a id="source-productpathdependency-type"></a> <a id="source-example-process"></a>

The `ProductPathDependency Type` tells the builder how the dependency path inside a `ProductPathDependency` should be treated. Naming a source file expands into dependencies on every product file that source generates. Wherever you can, lean on product files instead, since that keeps unintended dependencies out.

**azlmbr.asset.builder.ProductPathDependency Type**

```
# If the source asset depends on another product asset file the value should be SourceFile
azlmbr.asset.builder.ProductPathDependency_ProductFile
 
# If the source asset depends on another source asset the value should be ProductFile
azlmbr.asset.builder.ProductPathDependency_SourceFile
```

### Example: Process

What follows is a brief illustration of a job an asset builder might run once Asset Processor notices a new or modified source asset file within the watch folders matching its registered pattern.

```
# Using the incoming 'request' find the type of job via 'jobKey' to determine what to do
def on_process_job(args):
    try:
        # Get request information
        request = args[0]
         
        # Prepare output folder
        basePath, _ = os.path.split(request.sourceFile)
        outputPath = os.path.join(request.tempDirPath, basePath)
        os.makedirs(outputPath)
 
        # Write out a simple file
        productFileNameOnly = 'myfile.txt'
        filename = os.path.join(outputPath, productFileNameOnly)
        file = open(filename, "w+")
        file.write('some data')
        file.close()
 
        # Prepare output entry data
        productOutputs = []
        basePath, sceneFile = os.path.split(request.sourceFile)
        assetProductName = os.path.join(basePath, productFileNameOnly)
        outputFilename = os.path.join(request.tempDirPath, assetinfoFilename)
 
        # Create job product entry
        assetType = azlmbr.math.Uuid_CreateString('{F67CC648-EA51-464C-9F5E-4A9CE41A7F86}', 0)
        product = azlmbr.asset.builder.JobProduct(assetProductName, assetType, 0)
        product.dependenciesHandled = True
        productOutputs.append(product)
 
        # Fill out response object
        response = azlmbr.asset.builder.ProcessJobResponse()
        response.outputProducts = productOutputs
        response.resultCode = azlmbr.asset.builder.ProcessJobResponse_Success
        return response
    except:
        # An exception should record a proper failure
        response = azlmbr.asset.builder.ProcessJobResponse()
        response.resultCode = azlmbr.asset.builder.ProcessJobResponse_Crashed
        return response
```


Prerequisites: [owning command, object or section context](process-job-request.md).
