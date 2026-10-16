# Resource Type Specification: Values to Specify, Elements in the Type Definition, PermissionMetadata, ArnFormat, ArnFunction, HandlerFunction

<a id="source-values-to-specify"></a> <a id="source-elements-in-the-type-definition"></a> <a id="source-permissionmetadata"></a> <a id="source-arnformat"></a> <a id="source-arnfunction"></a> <a id="source-handlerfunction"></a>

Swap out the following placeholders in the template with your own values where needed.

****

| Item | Description |
| --- | --- |
| <resource–name> | Gives the resource a custom name, which has to be unique within the template. |
| <lambda–resource–name> | Names a `Custom::LambdaConfiguration` element you add to supply Lambda code for your types. You need this entry whenever you specify either the `ArnFunction` or `HandlerFunction` entries. |
| <lambda–timeout> | Sets the timeout, in seconds, applied to the named `ArnFunction` or `HandlerFunction` entries. |
| <lambda‑directory‑name> | Names a subdirectory to place under your gem's `\AWS\project-code\lambda-code` directory. That subdirectory holds the Lambda code needed by the `ArnFunction` or `HandlerFunction` entries. |
| <type–name> | Names an AWS CloudFormation type in the `AWS::` namespace, or a custom type prefixed with `Custom::`. |

### Elements in the Type Definition

The remaining elements that make up a type definition are described in this section.

### PermissionMetadata

Optional. Holds the metadata configuration that governs permissions for an instance of the type.

****

| Item | Description |
| --- | --- |
| &lt;action&gt; | Names an [IAM action] that instances of the resource type are allowed to hold in the role created for them. Wildcards are permitted. |
| <role‑mapping> | Names a default Cloud Canvas role mapping to apply to instances of this type. |

### ArnFormat

Required when `ArnFunction` is absent. Declares the ARN for instances of the resource as the *<arn–format>* format string. These substitutions are allowed:

****

| Item | Description |
| --- | --- |
| &lt;region&gt; | Names the region of the AWS CloudFormation stack. |
| <account–id> | Names the AWS account ID. |
| <resource‑name> | Names the physical resource ID of the resource instance. |

The example below declares the ARN for a Lambda function:

```
arn:aws:lambda:<region>:<account-id>:function:<resource-name>
```

### ArnFunction

Required when `ArnFormat` is absent. Names a module and function used to fetch the resource's ARN.

****

| Item | Description |
| --- | --- |
| <function‑handler> | Names a reference to a function in the string format: Module.Function. The module has to live in the resource_types subdirectory of your gem's ServiceLambda directory. |
| &lt;policy&gt; | Names an [IAM policy statement] that grants the permissions the Lambda function needs to run. You can leave out the HandlerPolicyStatement when the Lambda function needs no permissions. |

Some resources need `ArnFunction` because their ARN can't be worked out from the substitutions in `ArnFormat` — an Amazon SQS queue is one such case. An Amazon SQS queue has to call the `GetQueueAttributes` API to get its ARN. `ArnFunction` accepts the same substitutions that `ArnFormat` does.

**Note**
Make sure to declare any permissions your function needs within the `HandlerPolicyStatement` element of the `PermissionMetadata` field. Those permissions are shared with the `HandlerFunction` when one is present.

### HandlerFunction

Required whenever the type starts with `Custom::`. Names a module and function that runs custom code in reaction to the custom resource's `Create`, `Update,` and `Delete` events.

****

| Item | Description |
| --- | --- |
| <function‑handler> | Names a reference to a function in the string format: Module.Function. This module has to live in the resource_types subdirectory of your gem's ServiceLambda directory. |
| &lt;policy&gt; | Names an [IAM policy statement] that grants the permissions the Lambda function needs to run. You can leave out the HandlerPolicyStatement when the Lambda function needs no permissions. |

Custom resources (meaning entries under the `Resources` section shaped like `"Type": "Custom::<name>"`) should set their `ServiceToken` to reference the Cloud Canvas `ProjectResourceHandler`. The `ProjectResourceHandler` routes the events to your module so your custom code can run under the right permissions.

Be sure to declare any permissions your function needs within the `HandlerPolicyStatement` element of the `PermissionMetadata` field. Those permissions are shared with the `ArnFunction` when it is present. Custom resource handlers deal with the events [as defined by AWS CloudFormation].


Prerequisites: [owning command, object or section context](overview.md).
