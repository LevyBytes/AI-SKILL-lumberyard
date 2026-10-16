# Freeing Up AWS Resources: Freeing Up AWS Resources, The Cloud Canvas Cleanup Tool

<a id="source-freeing-up-aws-resources"></a> <a id="source-freeing-up-aws-resources-1"></a> <a id="source-the-cloud-canvas-cleanup-tool"></a>

Once you've spent a good while heavily testing or developing Lumberyard game projects that rely on Cloud Canvas, trying to create resources in AWS may fail or drop into rollback loops. You might, for instance, see error messages like these:

```
CREATE_FAILED for Configuration (AWS::S3::Bucket with ID "bucket_id"). You have attempted to create more buckets than allowed.
```

```
CREATE_FAILED for ServiceApi (Custom::ServiceApi with ID "api_id"). Failed to create resource. Unexpected RuntimeError occurred: [...] An error occurred (BadRequestException) when calling the ImportRestApi operation: 
Maximum number of API operations has been reached. Please contact AWS if you need additional API operations.
```

Such errors crop up when you run past the caps that some AWS services place on how many resources one account can create. How many resources an account is allowed swings by service and by resource. The table below lists a few caps for some AWS resources that commonly pair with Cloud Canvas:

****

| AWS Service | Limit | Information Link |
| --- | --- | --- |
| Amazon S3 | 100 buckets per account. | [Amazon Simple Storage Service (Amazon S3) Limits] |
| Amazon API Gateway | 60 APIs per account per region. | [Amazon API Gateway Limits, Pricing and Known Issues] |
| Amazon DynamoDB | Initially, 256 tables per region. | [Limits in DynamoDB] |

For more on the resource caps of individual AWS services, see the [AWS Service Limits] in the *AWS General Reference*.

If you have to, you can reach out to AWS customer service to raise the resource caps on some services. That said, when you're holding resources you no longer want, simply clearing them out of your account is often the easier route.

To clear unused resources out of AWS, you have these tools to choose from:
+ [The Cloud Canvas Cleanup Tool](the-cloud-canvas-cleanup-tool.md)
+ [The AWS Command Line Interface (CLI)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-aws-cli)
+  [The AWS Management Console](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-using-the-aws-management-console)

Of the three, the Cloud Canvas cleanup tool deletes resources the fastest.

### The Cloud Canvas Cleanup Tool

Bundled with the Lumberyard installation is the Cloud Canvas cleanup tool. It lets you delete from your account the AWS resources carrying a prefix you supply. You'll find the tool in the `lumberyard_version\dev\Tools\lmbr_aws\test` directory.
