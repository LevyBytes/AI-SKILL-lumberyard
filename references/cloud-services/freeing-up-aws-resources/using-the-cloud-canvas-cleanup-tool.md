# Freeing Up AWS Resources

<a id="source-using-the-cloud-canvas-cleanup-tool"></a> <a id="source-identifying-cloud-canvas-prefixes"></a> <a id="source-project-stacks"></a> <a id="source-project-stack-resources"></a> <a id="source-deployment-stacks"></a>

Before you reach for the cleanup tool, keep these points in mind:
+ Steer clear of the cleanup tool when your project stack name opens with an IAM user name you'd rather not delete. Running it anyway can wipe out the IAM user along with its roles and profiles.
+ Deleting an AWS resource permanently destroys whatever objects sit inside it. Delete an S3 bucket, for example, and every object within the bucket goes too.

**To use the Cloud Canvas cleanup tool**

1. Open a command prompt window.

1. Navigate to the `lumberyard_version\dev` directory.

1. Settle on the string prefix — full or partial — you'll pass to delete resources. For more information, see [Identifying Cloud Canvas Prefixes](using-the-cloud-canvas-cleanup-tool.md#source-identifying-cloud-canvas-prefixes).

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


Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
