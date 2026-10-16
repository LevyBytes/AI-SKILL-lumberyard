# Freeing Up AWS Resources: Deleting a Bucket, Removing a Bucket, Using the AWS Management Console

<a id="source-deleting-a-bucket"></a> <a id="source-removing-a-bucket"></a> <a id="source-using-the-aws-management-console"></a>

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

Prerequisites: [owning command, object or section context](the-cloud-canvas-cleanup-tool.md).
