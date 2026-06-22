# Full Screen Effect Nodes, Shadows Setup Node, Administering Cloud Canvas, Freeing Up Aws Resources

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Full Screen Effect Nodes; Shadows Setup Node; Administering Cloud Canvas; Freeing Up AWS Resources.

## Full Screen Effect Nodes

### Full Screen Effect Nodes

Full Screen Effect nodes lay post-processing effects over a sequence. You add them from the context menu of a Sequence or Director node.

**Topics**
+ [Radial Blur Node](cinematics-track-view-nodes-blur.md)
+ [Color Correction Node](cinematics-track-view-nodes-color-correction.md)
+ [Adding a Depth of Field Node](cinematics-track-view-nodes-dof.md)
+ [Screen Fader Node](cinematics-track-view-nodes-screen-fader.md)

## Shadows Setup Node

### Shadows Setup Node

The **Shadows Setup** node lets you bring sun shadow maps in or out across several frames of a sequence.

**To add a Shadows Setup node in the Track View**

1. Within the **Track View**, right-click the sequence (top node) or the **Director** node in the tree, then choose **Add Shadows Setup Node**.

1. Pick the **GSMCache** key beneath the **ShadowsSetup** node.

1. Double-click to drop the key onto its highlighted timeline row.

## Administering Cloud Canvas

### Administering Cloud Canvas

This section walks through administering your Lumberyard project's AWS account and how it taps the AWS cloud.

**Topics**
+ [Setting Up a Project to Use Resource Manager](cloud-canvas-rm-setup.md)
+ [Working with Deployments](cloud-canvas-ui-rm-deployments.md)
+ [Freeing Up AWS Resources](cloud-canvas-administration-aws-resource-cleanup.md)
+ [Understanding the Resource Manager Security System](cloud-canvas-rm-security.md)

## Freeing Up AWS Resources

### Freeing Up AWS Resources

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
+ [The Cloud Canvas Cleanup Tool](#cloud-canvas-administration-aws-resource-cleanup-using-the-cloud-canvas-cleanup-tool)
+ [The AWS Command Line Interface (CLI)](#cloud-canvas-administration-aws-resource-cleanup-aws-cli)
+  [The AWS Management Console](#cloud-canvas-administration-aws-resource-cleanup-using-the-aws-management-console)

Of the three, the Cloud Canvas cleanup tool deletes resources the fastest.

### The Cloud Canvas Cleanup Tool

Bundled with the Lumberyard installation is the Cloud Canvas cleanup tool. It lets you delete from your account the AWS resources carrying a prefix you supply. You'll find the tool in the `lumberyard_version\dev\Tools\lmbr_aws\test` directory.

### Prerequisites

To put the cleanup tool to work, you have to take care of the following:
+ Have access to a Windows computer.
+ Install Lumberyard on your computer.
+ Set up and configure an AWS admininstrator IAM profile and set an admininstrator profile name as default on your computer.

For more information, see [Step 2: Create an IAM User to Administer the Cloud Canvas Project](cloud-canvas-tutorial.md#cloud-canvas-tutorial-create-iam-admin) and [Step 4: Add Administrator Credentials to Lumberyard](cloud-canvas-tutorial.md#cloud-canvas-tutorial-enter-admin-creds) in the [Cloud Canvas tutorial](cloud-canvas-tutorial.md).
+ Install the [AWS CLI], [configure] it with an admininstrator IAM profile, and set it to your preferred region.

For steps on installing the AWS CLI on Windows, see [Installing the AWS Command Line Interface]. The AWS CLI needs Python. You're welcome to use the Python that ships with Lumberyard, as long as it's reachable on your system's `PATH`.
+ Use Cloud Canvas Resource Manager or the `lmbr_aws` tool to create a Cloud Canvas project stack.
**Note**
On a fresh Lumberyard installation where you need to clear out resources before a project stack can be created, run through the steps below.
In Project Configurator, set the default project to one that has the Cloud Canvas Common gem turned on.
Work out the name of the AWS profile you intend to use. To find existing profiles, look through either the `credentials` or `config` file inside the `%SystemDrive%\Users\user_name\.aws\` directory.
Enter the following command to configure the AWS CLI to use the profile.

```
     aws configure --profile profile_name
     ```
From the `lumberyard_installation\dev` directory, run the following command.

```
     lmbr_aws profile default --set profile_name
     ```
That drops the profile into the `DefaultProfile` section of the [user-settings.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. From Lumberyard version 1.15 on, the Cloud Canvas cleanup tool insists that a default profile be set in the `user-settings.json` file.
The example command below sets the default Cloud Canvas profile to `CloudCanvasAdmin` for the CloudGemDefectReportSample project at the Lumberyard installation location `C:\Lumberyard\`.

```
     C:\Lumberyard\dev>lmbr_aws profile default --set CloudCanvasAdmin
     ```
That command turns out the following output.

```
     [WAF] Engine Root: C:\Lumberyard\dev\
     Saving C:\Lumberyard\dev\Cache\CloudGemDefectReportSample\pc\User\AWS\user-settings.json

Default Profile: CloudCanvasAdmin
     ```

### Using the Cloud Canvas Cleanup Tool

Before you reach for the cleanup tool, keep these points in mind:
+ Steer clear of the cleanup tool when your project stack name opens with an IAM user name you'd rather not delete. Running it anyway can wipe out the IAM user along with its roles and profiles.
+ Deleting an AWS resource permanently destroys whatever objects sit inside it. Delete an S3 bucket, for example, and every object within the bucket goes too.

**To use the Cloud Canvas cleanup tool**

1. Open a command prompt window.

1. Navigate to the `lumberyard_version\dev` directory.

1. Settle on the string prefix — full or partial — you'll pass to delete resources. For more information, see [Identifying Cloud Canvas Prefixes](#cloud-canvas-administration-aws-resource-cleanup-identifying-cloud-canvas-prefixes).

1. Enter the following command:

```
   lmbr_aws --cleanup --prefix prefix_string
   ```

As an example, the command below clears out AWS resources opening with the prefix `cloudgemsamples`.

```
   lmbr_aws --cleanup --prefix cloudgemsamples
   ```

How long the command runs hinges on how many resources are involved.

1. Run the command again and again until the cleanup tool turns up nothing left to delete. Several passes may be needed. The cleanup tool deletes resources as they free up for deletion. Because it works through resources in type order, though, some won't be available to delete until after the script wraps.

The `--cleanup` argument outranks the other `lmbr_aws` arguments.

**Note**
The `lmbr_aws --cleanup` command fires the same script as the `cleanup` command script found in the `lumberyard_version\dev\Tools\lmbr_aws` directory. Either one accepts the same set of optional arguments laid out in the list below.

**Optional Arguments**

| Argument | Description |
| --- | --- |
| --aws-access-key | The AWS access key to use. |
| --aws-secret-key | The AWS secret access key to use. |
| --delete-global-resources | When `--region` is supplied, removes global resources such as IAM roles and Amazon S3 buckets. Without `--region`, the `--delete-global-resources` flag has no effect and is skipped.  This flag was introduced in Lumberyard version 1.16. |
| --except exception [exception …] | Leaves untouched any resources whose names begin with the listed prefixes. |
| -h, --help | Prints help text, then exits. |
| --prefix prefix [prefix ...] | Removes AWS stacks and Amazon S3 buckets whose names carry the given prefixes. |
| --profile profile | The AWS profile to use. Falls back to the default AWS profile if none is given. |
| --region region | The AWS region to use. Falls back to us-east-1 by default. |

#### Identifying Cloud Canvas Prefixes

To pin down which resources to remove, apply the Cloud Canvas naming conventions covered in this section. As a rule, whatever names you assigned when creating resources in Cloud Canvas Resource Manager or `lmbr_aws` are the names the AWS Management Console shows.

##### Project Stacks

Within Cloud Canvas, the name of a project stack maps directly to an AWS CloudFormation stack name. So a Cloud Canvas project stack you name `CloudGemSamples` shows up in the [AWS CloudFormation Console] under that same `CloudGemSamples` name.

##### Project Stack Resources

A resource that belongs to a Cloud Canvas project stack takes the form below.

```
ProjectStackName-ResourceName
```

By way of example, an Amazon S3 bucket named `Storage` inside a `CloudGemSamples` project stack shows up in the [Amazon S3 Console] as `CloudGemSamples-Storage.`

##### Deployment Stacks

Within AWS, a deployment stack name follows this pattern.

```
ProjectStackName-DeploymentStackName
```

To illustrate, a deployment stack called `TestDeployment` under a `CloudGemSamples` project stack appears in the [AWS CloudFormation Console] as `CloudGemSamples-TestDeployment.`

##### Deployment Stack Resources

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
+ [Amazon DynamoDB](#cloud-canvas-administration-aws-resource-cleanup-dynamodb)
+ [AWS Lambda](#cloud-canvas-administration-aws-resource-cleanup-aws-lambda)
+ [Amazon API Gateway](#cloud-canvas-administration-aws-resource-cleanup-api-gateway)
+ [Amazon S3](#cloud-canvas-administration-aws-resource-cleanup-amazon-s3)

### Prerequisites

Before you can work with the AWS CLI, finish the following:
+ Configure an AWS administrator IAM profile and make an administrator profile name the default on your machine.

To learn more, consult [Step 2: Create an IAM User to Administer the Cloud Canvas Project](cloud-canvas-tutorial.md#cloud-canvas-tutorial-create-iam-admin) and [Step 4: Add Administrator Credentials to Lumberyard](cloud-canvas-tutorial.md#cloud-canvas-tutorial-enter-admin-creds) within the [Cloud Canvas tutorial](cloud-canvas-tutorial.md).
+ Install the [AWS CLI], [configure] it against an administrator IAM profile, and point it at the region you prefer.

To learn how to set up the AWS CLI on Windows, Linux, macOS, or Unix, refer to [Installing the AWS Command Line Interface]. Python is a requirement for the AWS CLI. The Python build that ships with Lumberyard will work, as long as it sits on your system's `PATH`.

### Creating Script Files for Batch Deletion

One broadly handy ad hoc approach is to run a service-specific AWS CLI command that pipes a roster of resources out to a text file. From there you can either work with the text file programmatically or turn it into a shell script full of AWS CLI deletion commands. The sections that follow walk through this technique.

### Amazon DynamoDB

At a command prompt, run the command below to display the DynamoDB tables present in the current region.

```
aws dynamodb list-tables
```

When you need a different region, add the *--region *region_name** argument, like so.

```
aws --region us-west-2 dynamodb list-tables
```

Pipe that table listing into a text file with a command along these lines.

```
aws dynamodb list-tables >ddb_table_list.txt
```

In this example the output lands in a text file named `ddb_table_list.txt`.

Deleting a DynamoDB table through the AWS CLI follows this syntax.

```
aws dynamodb delete-table --table-name table_name
```

To build a shell script that wipes many or all tables together, edit the text file holding the `list-tables` output. Run a find-and-replace so that each table name is prefixed with the `aws dynamodb delete-table` command, then run a second find-and-replace to strip the trailing double quote and comma from every line. You end up with something like the following.

```
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemDynamicContent-hash-StagingSettingsTable
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-AnswerAggregations
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Answers-hash
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Questions
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemInGameSurvey-hash-Surveys
aws dynamodb delete-table --table-name CloudGemSamples-CGSamplesDeployment-CloudGemLeaderboard-hash-BannedPlayerTable
```

Rename the file with a `.cmd` or `.bat` extension (on Windows) and you can run the script to clear all the tables at once.

For further detail on the DynamoDB CLI commands, refer to [dynamodb].

### AWS Lambda

List your AWS Lambda functions with the command below.

```
aws lambda list-functions
```

The syntax below removes a Lambda function.

```
aws lambda delete-function --function-name function_name
```

Because the deletion syntax needs only the function name, build a script by filtering the `list-functions` JSON output on `FunctionName`. On Windows, the syntax below pipes the `list-functions` output through `findstr` and sends the result to a text file.

```
aws lambda list-functions | findstr /C:FunctionName >lambdafns.txt
```

That produces a file resembling this:

```
            "FunctionName": "CloudGemSamples-CGSamplesDep-Clo-ServiceLambda-hash",
            "FunctionName": "CloudGemSamples-AH-CoreResourceTypes-AWS_SQS_Queue",
            "FunctionName": "CloudGemSamples-AH-CoreResourceTypes-Custom_ServiceApi",
            "FunctionName": "CloudGemSamples-CRH-CoreResourceTypes-Custom_Helper",
            "FunctionName": "CloudGemSamples-CRH-CoreResourceTypes-Custom_Interfac-hash",
            "FunctionName": "CloudGemSamples-CGSamplesDep-PackageVoiceLines-hash",
```

As before, apply find-and-replace operations to convert the file into a deletion script, like the example below.

```
aws lambda delete-function --function-name CloudGemSamples-CGSamplesDep13-Clo-ServiceLambda-hash
aws lambda delete-function --function-name CloudGemSamples-AH-CoreResourceTypes-AWS_SQS_Queue
aws lambda delete-function --function-name CloudGemSamples-AH-CoreResourceTypes-Custom_ServiceApi
aws lambda delete-function --function-name CloudGemSamples-CRH-CoreResourceTypes-Custom_Helper
aws lambda delete-function --function-name CloudGemSamples-CRH-CoreResourceTypes-Custom_Interfac-hash
aws lambda delete-function --function-name CloudGemSamples-CGSamplesDep13-PackageVoiceLines-hash
```

For further detail on the AWS Lambda CLI commands, refer to [lambda].

### Amazon API Gateway

Removing a REST API from API Gateway requires you to give the ID of that REST API.

```
aws apigateway delete-rest-api --rest-api-id rest_api_id
```

Use the `get-rest-apis` command to enumerate the APIs in API Gateway.

```
aws apigateway get-rest-apis
```

On Windows, filter the `get-rest-apis` output by ID as shown below.

```
aws apigateway get-rest-apis | findstr /C:id >gatewayapis.txt
```

For further detail on the API Gateway CLI commands, refer to [apigateway].

### Amazon S3

With Amazon S3, empty buckets can be **deleted**, while non-empty buckets must be **removed**.

**Note**
These commands apply only to unversioned buckets. By default Amazon S3 buckets are unversioned. For details, see [Using Versioning] in the *Amazon Simple Storage Service Developer Guide*.

#### Getting a List of Bucket Names

Pull up a roster of your S3 bucket names with the command below.

```
aws s3api list-buckets --query Buckets[].Name
```

#### Deleting a Bucket

The syntax below removes an empty S3 bucket:

```
aws s3api delete-bucket --bucket bucket_name
```

#### Removing a Bucket

For a non-empty bucket, reach for the `rb` (remove bucket) command together with the `--force` flag.

```
aws s3 rb s3://bucket_name --force
```

The example below first clears every object out of the `cloudgemsamples-cloudgemportal-hash` bucket and then drops the bucket itself.

```
aws s3 rb s3://cloudgemsamples-cloudgemportal-hash --force
```

For further detail on the high-level Amazon S3 CLI commands, refer to [s3]. For the more granular Amazon S3 CLI commands, refer to [s3api].

### Using the AWS Management Console

The [AWS Management Console] lets you remove individual AWS resources from your account by hand. That said, when there are a lot of resources to clear, the Cloud Canvas cleanup tool or the AWS CLI will get the job done faster.

**To delete an Amazon S3 bucket**

1. Log in to the AWS Management Console and bring up the Amazon S3 console.

1. Spot a bucket you no longer need.

1. Click the line entry for that bucket.

1. Press the **Empty Bucket** button.

1. Walk through the modal prompts to empty the bucket and confirm.

1. Press the **Delete Bucket** button.

1. Walk through the modal prompts to delete the bucket and confirm.

**To delete an API from API Gateway**

1. Log in to the AWS Management Console and bring up the API Gateway console.

1. From the top-right of the management console, select the AWS region whose resources you intend to delete.

1. Spot an API you no longer need.

1. Click the API.

1. Open the **Actions** menu.

1. Pick **Delete API** from the menu.

1. Walk through the prompts in the **DeleteRestApi** dialog box to confirm removing the API.

**To delete AWS CloudFormation stacks**

1. Log in to the AWS Management Console and bring up the AWS CloudFormation console.

1. From the top-right of the management console, select the AWS region whose resources you intend to delete.

1. Spot an AWS CloudFormation stack you no longer need.

1. Click the stack to select it.

1. Open the **Actions** menu.

1. Pick **Delete Stack** from the drop-down list.
**Note**
Should termination protection be turned on for the stack, you have to lift that protection before the stack can be deleted.

1. Walk through the prompts to confirm removing the stack.
