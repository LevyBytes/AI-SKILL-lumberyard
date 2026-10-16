# Versioning of Custom Resources

<a id="source-versioning-of-custom-resources"></a> <a id="source-versioning-of-custom-resources-1"></a> <a id="source-version-coercion"></a> <a id="source-retention-of-lambda-functions"></a> <a id="source-removing-unused-custom-resource-code"></a> <a id="source-physical-ids"></a>

Through Lumberyard 1.15 and earlier, custom resource instance events were always processed by the latest version of the Lambda code. That led to rollback trouble whenever newer versions of the same code handled resources that already existed.

As of Lumberyard version 1.16, custom resources are pinned by default to whichever version of the code originally created them. So when the code changes and an existing resource instance gets updated or deleted, the very version that created the resource is what processes the event.

Deploying new custom resource code doesn't overwrite the older code. Whatever resources you create with the new code become bound to that new code version.

### Version Coercion

When you need to, you can override a custom resource's lock to the code version that created it. To point a custom resource instance's update and delete events at a different Lambda function version, set a value for `CustomResourceVersion` in the Cloud Canvas metadata, taking the version from the [AWS Lambda console].

**Example**
In the code below, `CustomResourceVersion` is set to `3`.

```
"MyCustomResource": {
    "Metadata": {
        "CloudCanvas": {
            "CustomResourceVersion": "3"
        }
    },
    "Type": "Custom::MyCustomType",
    "Properties": {
        "ServiceToken": {
            "Ref": "ProjectResourceHandler"
        }
    }
}
```

Once that change is in place, the version of the Lambda function you named handles the resource the next time it is updated or deleted.

Strip out the `CustomResourceVersion` metadata entry and the default behavior returns — the version that created the resource processes it. So if you want a custom resource to keep using a newer handler version, you must always specify a value for `CustomResourceVersion`.

**Warning**
Forcing a custom resource to handle events with code other than the code that created it leaves the resource group open to rollback failure. Choosing which Lambda function version your instance should use is on you. The AWS Lambda console is where you find the version.

**Note**
You're allowed to set `CustomResourceVersion` to `$LATEST`. Doing so, though, brings back the unsafe pre-1.16 behavior of using the newest Lambda code version to process custom resource instance events. Steer clear of this in any environment where a failed stack update isn't acceptable.

### Retention of Lambda Functions

Before Lumberyard version 1.16, deleting a type definition and then updating your project stack would also delete the Lambda functions tied to that type definition. Those functions could include custom resource handler Lambda or ARN handler Lambda functions.

That behavior could trigger rollback errors and leave a stack potentially beyond recovery when you tried to update instances of the resource type. For that reason, the Lambda functions attached to resource types now stay in your account indefinitely and are removed only when the project itself is deleted.

**Note**
Lambda functions get deleted in AWS only when you run `lmbr_aws project delete`. Delete your project stack locally but not in AWS, and the Lambda functions tied to your resource types stick around. To clear them, you can turn to the AWS console or the [Cloud Canvas cleanup tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-tool). Since the cleanup tool can be highly destructive, use it carefully and keep it away from production deployments.

### Removing Unused Custom Resource Code

As you develop fresh custom resources or upgrade existing ones, Lambda function versions that no longer back any instance can stay behind in your AWS account. In most situations these orphaned Lambda functions won't affect your AWS account's [Lambda Limits].

If you do need to clear such instances, run the command below:

```
lmbr_aws project clean-custom-resources
```

That command wipes every custom resource Lambda function in a project meeting all of these conditions:
+ The function is not the most recent version.
+ No existing custom resource instances were created using that version.
+ No custom resource instances are currently using that version through the [version coercion](version-coercion.md) technique.

### Physical IDs

In the past, the `PhysicalResourceId` a custom resource handler returned matched the physical ID of the resource within its AWS CloudFormation stack.

With versioning arriving in Lumberyard 1.16, custom resources tuck their own version information into AWS CloudFormation's `PhysicalResourceId`. When you're writing a Lambda function and need the embedded ID out of the AWS CloudFormation physical ID, call the `get_embedded_physical_id` function, as shown below.

```
from cgf_utils import custom_resource_utils 
actual_physical_id = custom_resource_utils.get_embedded_physical_id(stack_physical_id)
```

For this module to be reachable, confirm that the `.import` file in your Lambda function directory lists `CloudGemFramework.Utils`.

You'll find the source code in the `lumberyard_version\dev\Gems\CloudGemFramework\vN\AWS\common-code\Utils\cgf_utils\cgf_utils.custom_resource_utils.py` module.
