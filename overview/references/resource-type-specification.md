# Resource Type Specification, Versioning Of Custom Resources, Running Aws Api Jobs Using The Cloud Gem Framework

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Resource Type Specification; Versioning of Custom Resources; Running AWS API Jobs Using the Cloud Gem Framework.

## Resource Type Specification

### Resource Type Specification

You declare resource types within a Cloud Canvas `project-template.json` file. For the types Cloud Canvas supports natively, that file sits at `Gems\CloudGemFramework\version\AWS\project-template.json`, where the existing resource carries the name `CoreResourceTypes`.

**Note**
This file isn't meant for you to touch. Nothing stops you from editing it to add new types or even alter support for existing ones. However, anyone you share your gem with won't receive or be able to use those changes.

For the new types you intend to add support for in your gem, the template file is located at `lumberyard_version\dev\Gems\gem_name\AWS\project_template.json`.

Within the template, resources are declared as follows:

```
{
    "Resources": {
        "<resource-name>": {
            "Type": "Custom::ResourceTypes",
            "Properties": {
                "ServiceToken": {
                    "Fn::GetAtt": [
                        "ProjectResourceHandler",
                        "Arn"
                    ]
                },
                "LambdaConfiguration": <lambda-configuration>,
                "LambdaTimeout": <seconds>,
                "Definitions": {
                    <definition>,
                    <definition>,
                    ...
                }
            }
        },
        "<lambda-resource-name>": <lambda-resource-definition>
    }
}

<lambda-configuration> := {
    "Fn::GetAtt": {
        [ "<lambda-resource-name>", "ComposedLambdaConfiguration" ]
    }
}

<definition> :=
    "<type-name>": {
        "PermissionMetadata": {
            "RestrictActions": [ "<action>", "<action>", ... ],
            "DefaultRoleMappings": [
                <role-mapping>,
                <role-mapping>,
                ...
            ]
        },
        "ArnFormat": "<arn-format>",
        "ArnFunction": <lambda-function-spec>,
        "HandlerFunction": <lambda-function-spec>,
        "DisplayInfo": {
            "AWSConsoleUrls": [
                <console-url>
            ]
        }
    }

<console-url> := {
    "Label": "<label>",
    "Url": "<url>"
}

<lambda-function-spec> := {
    "Function": "<function-handler>",
    "HandlerPolicyStatement": [
        <policy>,
        <policy>,
        ...
    ],
}

<lambda-resource-definition> := {
    "Properties": {
        "ConfigurationBucket": {
            "Ref": "Configuration"
        },
        "ConfigurationKey": {
            "Ref": "ConfigurationKey"
        },
        "FunctionName": "<lambda-folder-name>",
        "Runtime": "python3.7",
        "ServiceToken": {
            "Fn::GetAtt": [
                "ProjectResourceHandler",
                "Arn"
            ]
        }
    },
    "Type": "Custom::LambdaConfiguration"
}
```

### Values to Specify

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
| <action> | Names an [IAM action] that instances of the resource type are allowed to hold in the role created for them. Wildcards are permitted. |
| <role‑mapping> | Names a default [Cloud Canvas role mapping](cloud-canvas-built-in-roles-and-policies.md#cloud-canvas-rm-security-roles-policies-role-mapping-metadata) to apply to instances of this type. |

### ArnFormat

Required when `ArnFunction` is absent. Declares the ARN for instances of the resource as the *<arn–format>* format string. These substitutions are allowed:

****

| Item | Description |
| --- | --- |
| <region> | Names the region of the AWS CloudFormation stack. |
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
| <policy> | Names an [IAM policy statement] that grants the permissions the Lambda function needs to run. You can leave out the HandlerPolicyStatement when the Lambda function needs no permissions. |

Some resources need `ArnFunction` because their ARN can't be worked out from the substitutions in `ArnFormat` — an Amazon SQS queue is one such case. An Amazon SQS queue has to call the `GetQueueAttributes` API to get its ARN. `ArnFunction` accepts the same substitutions that `ArnFormat` does.

**Note**
Make sure to declare any permissions your function needs within the `HandlerPolicyStatement` element of the `PermissionMetadata` field. Those permissions are shared with the `HandlerFunction` when one is present.

### HandlerFunction

Required whenever the type starts with `Custom::`. Names a module and function that runs custom code in reaction to the custom resource's `Create`, `Update,` and `Delete` events.

****

| Item | Description |
| --- | --- |
| <function‑handler> | Names a reference to a function in the string format: Module.Function. This module has to live in the resource_types subdirectory of your gem's ServiceLambda directory. |
| <policy> | Names an [IAM policy statement] that grants the permissions the Lambda function needs to run. You can leave out the HandlerPolicyStatement when the Lambda function needs no permissions. |

Custom resources (meaning entries under the `Resources` section shaped like `"Type": "Custom::<name>"`) should set their `ServiceToken` to reference the Cloud Canvas `ProjectResourceHandler`. The `ProjectResourceHandler` routes the events to your module so your custom code can run under the right permissions.

Be sure to declare any permissions your function needs within the `HandlerPolicyStatement` element of the `PermissionMetadata` field. Those permissions are shared with the `ArnFunction` when it is present. Custom resource handlers deal with the events [as defined by AWS CloudFormation].

### DisplayInfo

Optional. Holds user interface details to show. For now this is solely *<console-url>*, made up of a *<label>* and a *<url>*. The *<url>* is relative to  and can take the same substitutions as `ArnFormat`.

The example below declares links to view resources in the AWS Management Console and in CloudWatch Logs.

```
"AwsConsoleUrls": [
        {
        "Label": "View resource in AWS console",
        "Url":
          "/lambda/#/functions/<resource-name>"
        },
        {
        "Label": "View CloudWatch Logs",
        "Url":
          "/cloudwatch/?#logStream:group=/aws/lambda/<resource-name>"
        }
        ]
```

## Versioning of Custom Resources

### Versioning of Custom Resources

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
Lambda functions get deleted in AWS only when you run `lmbr_aws project delete`. Delete your project stack locally but not in AWS, and the Lambda functions tied to your resource types stick around. To clear them, you can turn to the AWS console or the [Cloud Canvas cleanup tool](cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-tool). Since the cleanup tool can be highly destructive, use it carefully and keep it away from production deployments.

### Removing Unused Custom Resource Code

As you develop fresh custom resources or upgrade existing ones, Lambda function versions that no longer back any instance can stay behind in your AWS account. In most situations these orphaned Lambda functions won't affect your AWS account's [Lambda Limits].

If you do need to clear such instances, run the command below:

```
lmbr_aws project clean-custom-resources
```

That command wipes every custom resource Lambda function in a project meeting all of these conditions:
+ The function is not the most recent version.
+ No existing custom resource instances were created using that version.
+ No custom resource instances are currently using that version through the [version coercion](#cloud-canvas-cgf-adding-aws-resources-versioning-version-coercion) technique.

### Physical IDs

In the past, the `PhysicalResourceId` a custom resource handler returned matched the physical ID of the resource within its AWS CloudFormation stack.

With versioning arriving in Lumberyard 1.16, custom resources tuck their own version information into AWS CloudFormation's `PhysicalResourceId`. When you're writing a Lambda function and need the embedded ID out of the AWS CloudFormation physical ID, call the `get_embedded_physical_id` function, as shown below.

```
from cgf_utils import custom_resource_utils
actual_physical_id = custom_resource_utils.get_embedded_physical_id(stack_physical_id)
```

For this module to be reachable, confirm that the `.import` file in your Lambda function directory lists `CloudGemFramework.Utils`.

You'll find the source code in the `lumberyard_version\dev\Gems\CloudGemFramework\vN\AWS\common-code\Utils\cgf_utils\cgf_utils.custom_resource_utils.py` module.

### ARN Handlers

ARN handlers, in contrast to custom resource handlers, are not version-locked. Working out an ARN is usually a straightforward operation with no need for versioning.

### Backwards Compatibility

Custom resources that were created in Lumberyard projects before 1.16 will keep using the newest version of the custom resource Lambda code for their update and delete events. To gain the safety that versioning brings, you have to delete the existing custom resource instances and create them anew.

## Running AWS API Jobs Using the Cloud Gem Framework

### Running AWS API Jobs Using the Cloud Gem Framework

****

| --- |
| The Cloud Gem Framework and this documentation are in preview release and are subject to change. |

Through C++ classes supplied by the Cloud Gem Framework Gem, you can run any C++ AWS API call by way of the Lumberyard job execution system. That lets the operation run on background threads under the job system's management.

**To use AWS API Jobs in your project**

1. Within [Creating Lumberyard projects](configurator-intro.md), turn on the **Cloud Canvas Common** and **Cloud Gem Framework** gems for your project.

1. Placing the code that uses AWS inside a gem is what we recommend, though it isn't mandatory. If you do go the gem route, make the **Cloud Gem Framework** and **Cloud Canvas Common** gems dependencies of your gem by inserting the following into your gem's `gem.json` file.

```
   "Dependencies": [
       {
           "Uuid" : "6fc787a982184217a5a553ca24676cfa",
           "VersionConstraints": [ "~>0.1" ],
           "_comment": "CloudGemFramework"
       },
       {
           "Uuid" : "102e23cf4c4c4b748585edbce2bbdc65",
           "VersionConstraints": [
               "~>0.1"
           ],
           "_comment": "CloudCanvasCommon"
       }
   ],
   ```

1. Activate your gem for your project.

1. Make the changes below in your gem or game project's `.wscript` file:

1. To the list of includes, add:

```
      bld.Path('Code/SDKs/AWSNativeSDK/include')
      ```

1. To the list of used static libraries, add `CloudGemFrameworkStaticLibrary`.

1. Add `AWS_CPP_SDK_CORE` plus whichever other AWS API dynamic libraries you need. For the available aliases such as `AWS_CPP_SDK_LAMBDA` and the rest of the library names, see the `dev\_WAF_\3rd_party\aws_native_sdk_shared.json` file.

1. For operating systems other than Windows, add the security libraries, as in the `.wscript` file for a gem below.

```
      SUBFOLDERS = []

def build(bld):

import lumberyard_sdks

bld.DefineGem(
              includes = [bld.Path('Code/SDKs/AWSNativeSDK/include')],
              file_list = ['cloudcanvassample.waf_files'],
              use = ['CloudGemFrameworkStaticLibrary'],
              uselib = ['AWS_CPP_SDK_CORE', 'AWS_CPP_SDK_LAMBDA'],
              darwin_lib = ['curl'],
              linux_lib = ['curl'],
              ios_lib = ['curl'],
              appletv_lib = ['curl'],

ios_framework = [ 'security' ],
              appletv_framework = [ 'security' ]
          )

bld.recurse(SUBFOLDERS)
      ```

1. Pull in the `CloudGemFramework\AwsApiJob.h` header along with the AWS SDK headers an API call requires, as shown below:

```
   #include <CloudGemFramework/AwsApiRequestJob.h>

#pragma warning(disable: 4355) // <future> includes ppltasks.h which throws a C4355 warning: 'this' used in base member initializer list
   #include <aws/lambda/LambdaClient.h>
   #include <aws/lambda/model/InvokeRequest.h>
   #include <aws/lambda/model/InvokeResult.h>
   #include <aws/core/utils/Outcome.h>
   #include <aws/core/utils/memory/stl/AWSStringStream.h>
   #pragma warning(default: 4355)
   ```

1. Run an AWS API job using code along the lines below. Another option is to derive from the job class (such as `LambdaInvokeRequestJob` here) and supply overrides for the `OnSuccess` and `OnFailure` methods.

```
   using LambdaInvokeRequestJob = AWS_API_REQUEST_JOB(Lambda, Invoke);

auto job = LambdaInvokeRequestJob::Create(
       [](LambdaInvokeRequestJob* job) // OnSuccess handler - runs on job thread
       {
           Aws::IOStream& stream = job->result.GetPayload();
           std::istreambuf_iterator<AZStd::string::value_type> eos;
           AZStd::string content = AZStd::string{std::istreambuf_iterator<AZStd::string::value_type>(stream),eos};
           AZ_Printf("Example", "Got response %s", content.c_str());
       },
       [](LambdaInvokeRequestJob* job) // OnError handler (optional) - runs on job thread
       {
           AZ_Printf("Example", "Was error %s", job->error.GetMessageA().c_str());
       }
   );

AZStd::string content = "...";

std::shared_ptr<Aws::StringStream> stream = std::make_shared<Aws::StringStream>();
   *stream << content.c_str();

job->request.SetFunctionName("...");
   job->request.SetBody(stream);
   job->Start();
   ```

1. When your project relies on the **Cloud Canvas Resource Manager**, fetch, per resource group, the AWS resource's logical resource ID alongside its physical resource ID. Those IDs steer your AWS API call to the right resource for the active deployment, which keeps your development, test, and shipped versions of a game from stepping on one another.

```
   #include <CloudCanvasCommon/CloudCanvasCommonBus.h>

AZStd::string functionName;
   EBUS_EVENT_RESULT(functionName, CloudCanvasCommon::CloudCanvasCommonRequestBus, GetLogicalToPhysicalResourceMapping, "RESOURCE-GROUP.RESOURCE");

job->request.SetFunctionName(functionName.c_str());
   ```

1. When your project relies on the **Cloud Canvas Resource Manager**, the AWS API call goes out under the player's AWS credentials, which come from the anonymous Amazon Cognito Identitypool that Cloud Canvas sets up for your project. If you aren't using **Cloud Canvas Resource Manager**, or you'd rather use other credentials, code like the following lets you override the default configuration.

```
   #include <aws/core/auth/AWSCredentialsProvider.h>

LambdaInvokeRequestJob::Config config(LambdaInvokeRequestJob::GetDefaultConfig());
   const char* accessKey = "...";
   const char* secretKey = "...";
   config.credentialsProvider = std::make_shared<Aws::Auth::SimpleAWSCredentialsProvider>(accessKey, secretKey);
   config.requestTimeoutMs = 20000;

auto job = LambdaInvokeRequestJob::Create(
       ..., // OnSuccess handler
       ..., // OnError handler
       &config
   );
   ```
