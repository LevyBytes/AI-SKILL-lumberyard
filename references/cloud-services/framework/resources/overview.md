# Resources: Resources

<a id="source-resources"></a> <a id="source-resources-1"></a>

The resources declared in the cloud gem's [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file are what a cloud gem's service API is built on. These are a cloud gem's central resources:
+ `ServiceAPI` – An AWS CloudFormation custom resource that the Cloud Gem Framework supplies. This resource's handler sets up API Gateway to consume the cloud gem's `swagger.json` file.
+ `ServiceLambda` – An AWS Lambda function carrying out the cloud gem's behavior.
+ `ServiceLambdaConfiguration` – An AWS CloudFormation custom resource that Cloud Canvas Resource Manager supplies and that [configures](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) the `ServiceLambda` resource.

Drop definitions for these resources into a `resource-template.json` file by running the command below.

```
lmbr_aws cloud-gem-framework add-service-api-resources --resource-group <gem-name>
```

Beyond adding the resources just mentioned, the `add-service-api-resources` command also handles the following:
+ Drops a `swagger.json` file into the cloud gem's AWS directory when one isn't already there.
+ Adds the `ServiceAPI` and `ServiceLambda` resources to the `AccessControl` resource definition's `DependsOn` property. That guarantees AWS CloudFormation handles the `AccessControl` resource only after the `ServiceAPI` and `ServiceLambda` resources have been handled.

Putting the service API resources you add to a `resource-template.json` file to use means pushing those resources up to AWS. To upload them, run the `lmbr_aws resource-group upload` command, run the `lmbr_aws deployment upload` command, or choose **Upload Resources** in the **Resource Manager** feature of Lumberyard Editor.
