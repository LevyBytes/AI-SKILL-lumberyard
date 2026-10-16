# Freeing Up AWS Resources

<a id="source-deployment-stack-resources"></a> <a id="source-viewing-prefixes-in-the-aws-management-console"></a> <a id="source-notes-regarding-the-cleanup-tool"></a> <a id="source-aws-command-line-interface-cli"></a> <a id="source-prerequisites-1"></a> <a id="source-creating-script-files-for-batch-deletion"></a>

Resource names within a Cloud Canvas deployment stack take this shape.

```
ProjectStackName-DeploymentName-ResourceGroupOrGemName-ResourceName
```

Consider a `CloudGemSamples` project stack with a `TestDeployment` deployment stack. If that `TestDeployment` holds a cloud gem named `TestGem` backed by an Amazon S3 bucket named `GemResourceBucket`, then the [Amazon S3 Console] lists the bucket as `CloudGemSamples-TestDeployment-TestGem-GemResourceBucket`.

##### Viewing Prefixes in the AWS Management Console

Picking out which resources to remove can be done through the [AWS Management Console].

**To view AWS CloudFormation stacks**

1. Log in to the AWS Management Console and bring up the AWS CloudFormation console.

1. From the top-right of the management console, select the AWS region whose resources you intend to delete.

1. Pick out the AWS CloudFormation stack(s) you no longer need.

1. Apply the Cloud Canvas naming rules to work out the prefix to feed into the Cloud Canvas cleanup tool.

**To identify orphaned resource(s)**

1. Bring up the [AWS Console] for whatever resource you suspect is orphaned (for instance, the [Amazon S3 Console] or the [Amazon API Gateway Console]).

1. From the top-right of the management console, select the AWS region whose resources you intend to delete.

1. Spot a resource you no longer need.

1. Apply the Cloud Canvas naming rules to work out the prefix to feed into the Cloud Canvas cleanup tool.

#### Notes Regarding the Cleanup Tool

Keep the following in mind whenever you run the Cloud Canvas cleanup tool.
+ A full prefix isn't necessary. Whatever string you give it is matched against every resource whose name begins with that string. So passing the prefix `Cloud` deletes all resources starting with `Cloud` (such as `CloudGemSamples`), including any that AWS CloudFormation generated.
+ An Amazon S3 bucket/*aws_resource* may appear not to delete even when it is already empty and still showing in the management console.

After a resource is removed, a stale (ghost) reference to it can linger in the AWS Management Console. Trying to delete that resource again with the cleanup tool or the AWS CLI returns an error stating the resource is missing. For instance, deleting an already-deleted S3 bucket produces a message such as this:

```
  ERROR An error occurred (NoSuchBucket) when calling the ListObjectVersion operation: The specified bucket does not exist.
```

Such an error is your confirmation that the resource is gone. It no longer counts toward your resource limits or your costs, and AWS clears the ghost reference on its own within 24 to 72 hours.
+ You may hit errors if you remove the Cloud Canvas project stack prefix tied to your current Lumberyard project and then issue Cloud Canvas Resource Manager or `lmbr_aws` commands. That happens because the resources the project still expects are no longer present in AWS.

One fix is to delete the `lumberyard_version\dev\project_name\AWS\local-project-settings.json` file, which Cloud Canvas Resource Manager and `lmbr_aws` recreate automatically. Alternatively, edit the `ProjectStackId` section of `local-project-settings.json` to strip out the resources that were deleted. You should likewise edit the `Mappings` section of the `lumberyard_version\dev\Cache\game\OS\user\AWS\user-settings.json` file to drop references to the deleted resources.

### AWS Command Line Interface (CLI)

The AWS Command Line Interface lets you remove resources from particular AWS services in your account. Below are a handful of handy commands for the AWS services frequently paired with Cloud Canvas:
+ [Amazon DynamoDB](amazon-dynamo-db.md)
+ [AWS Lambda](aws-lambda.md)
+ [Amazon API Gateway](aws-lambda.md)
+ [Amazon S3](aws-lambda.md)

### Prerequisites

Before you can work with the AWS CLI, finish the following:
+ Configure an AWS administrator IAM profile and make an administrator profile name the default on your machine.

To learn more, consult [Step 2: Create an IAM User to Administer the Cloud Canvas Project](../tutorial-getting-started-with-cloud-canvas/prerequisites.md) and [Step 4: Add Administrator Credentials to Lumberyard](../tutorial-getting-started-with-cloud-canvas/add-administrator-credentials-to-lumberyard.md) within the [Cloud Canvas tutorial](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-tutorial.md).
+ Install the [AWS CLI], [configure] it against an administrator IAM profile, and point it at the region you prefer.

To learn how to set up the AWS CLI on Windows, Linux, macOS, or Unix, refer to [Installing the AWS Command Line Interface]. Python is a requirement for the AWS CLI. The Python build that ships with Lumberyard will work, as long as it sits on your system's `PATH`.

### Creating Script Files for Batch Deletion

One broadly handy ad hoc approach is to run a service-specific AWS CLI command that pipes a roster of resources out to a text file. From there you can either work with the text file programmatically or turn it into a shell script full of AWS CLI deletion commands. The sections that follow walk through this technique.


Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
