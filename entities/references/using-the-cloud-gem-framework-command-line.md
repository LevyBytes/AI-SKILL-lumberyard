# Using The Cloud Gem Framework Command Line, Custom Resources

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using the Cloud Gem Framework Command Line; Custom Resources.

## Using the Cloud Gem Framework Command Line

### Using the Cloud Gem Framework Command Line

The `lmbr_aws cloud-gem-framework` command line is what you reach for when working with Cloud Canvas [Cloud Gems](cloud-canvas-cloud-gems-intro.md) and the [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md).

**Note**
General details about the `lmbr_aws` command line tool, such as shared syntax, configuration, and arguments, live in [Using the Cloud Canvas Command Line](cloud-canvas-command-line.md).

### Commands

What follows are the specifics of the `lmbr_aws cloud-gem-framework` commands.

### add-service-api-resources

Adds to a resource group the resources that back a `swagger.json` file-based service API.

The `add-service-api-resources` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group or cloud gem to name.
+ `--force`

Optional. Overwrites resource definitions that already exist. Without it, existing definitions sharing the same names are left alone.

For more on the `add-service-api-resources` command, refer to [Resources](cloud-canvas-cgf-service-api-resources.md) in the [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) documentation and to [Getting Started with the Cloud Gem Framework](cloud-canvas-cgf-getting-started.md).

### create-portal-administrator

Sets up a Cloud Gem Portal administrator account when one does not already exist.

The `create-portal-administrator` command recognizes the following argument:
+ `--silent-create-admin` – Carries out the command while producing no output.

### generate-service-api-code

Builds the component and Lambda function code for a service API defined in a gem or resource group `swagger.json` file. The output code lands in subdirectories beneath the `\dev\Gems\<gem-name>\Code` directory.

The `generate-service-api-code` command recognizes the arguments below:
+ `--gem {gem-path}` or `-g {gem-path}`, `--resource-group {resource-group-path}` or `-r {resource-group-path}`

Required. Points to the cloud gem or resource group subdirectory that supplies the `swagger.json` file used for code generation (for instance, `C:\lumberyard_version\dev\Gems\MyCloudGem\v1`).
+ `--component-client-path {component-client-path}`

Optional. Where the component client code files `<gem-name>ClientComponent.h` and `<gem-name>ClientComponent.cpp` are written. By default they go to the `\dev\Gems\{cloud-gem-name}\vN\Code\AWS\ServiceApi` directory.
+ `--update-waf-files`

Optional. Lists the generated `.h` and `.cpp` code files in the `.waf_files` file under the gem's `\dev\Gems\<gem name>\Code` subdirectory. That `.waf_files` file is the manifest the Waf build of the gem reads.

Below is a sample `.waf_files` file for a gem named `MyCloudGem`. Its complete path is `\dev\Gems\MyCloudGem\Code\mycloudgem.waf_files`.

```
  {
      "auto": {
          "Include": [
              "Include/MyCloudGem/MyCloudGemBus.h",
              "AWS/ServiceApi/MyCloudGemClientComponent.h"
          ],
          "Source": [
              "Source/MyCloudGemModule.cpp",
              "Source/MyCloudGemSystemComponent.cpp",
              "Source/MyCloudGemSystemComponent.h",
              "AWS/ServiceApi/MyCloudGemClientComponent.cpp"
          ]
      },
      "none": {
          "Source": [
              "Source/StdAfx.cpp",
              "Source/StdAfx.h"
          ]
      }
  }
  ```

For more on the `generate-service-api-code` command, refer to [Generating a Game Client](cloud-canvas-cgf-service-api-game-clients.md#cloud-canvas-cgf-service-api-game-clients-generating) and [Getting Started with the Cloud Gem Framework](cloud-canvas-cgf-getting-started.md) For more about Waf, refer to [Using the Waf Build System](waf-intro.md).

### open-cloud-gem-portal, open-portal, cloud-gem-portal

Mints a presigned URL and launches the Cloud Gem Portal in your default browser with it.

The `open-cloud-gem-portal` command and its equivalents recognize the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. When the *{role-name}* given in `--role` is a deployment access role, this picks the deployment to use. Leave `--deployment` off and the project's default deployment applies.
+ `--duration-seconds {duration-in-seconds}`

Optional. How many seconds pass before the URL and temporary credentials expire. Use this to change the session length.
+ `--show-current-encryption-object`

Optional. Prints the Cloud Gem Portal's active AES passphrase and initialization vector without producing a fresh encrypted payload.
+ `--show-encryption-object`

Optional. Prints, for the encryption object the Cloud Gem Portal decrypts Lumberyard's data with, the freshly minted AES passphrase together with its initialization vector.
+ `--role {role-name}`

Names an IAM role for the Cloud Gem Portal website to assume. It can be `ProjectOwner`, `DeploymentOwner`, or any other project or deployment access role. The credentials drawn from the `~/.aws/credentials` file have to be capable of assuming the named role.

### remove-service-api-resources

Strips out of a resource group the resources backing a `swagger.json` file–based service API operation.

The `remove-service-api-resources` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group to name.

### service-api-process-swagger

Reads the Cloud Canvas extension objects declared in a `swagger.json` file and emits swagger definitions ready for import into Amazon API Gateway.

The `service-api-process-swagger` command recognizes the arguments below:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group to name.
+ `--input {file-path}`

Optional. The file the `swagger` JSON is read from. For cloud gems shipped with Lumberyard, this defaults to `dev\Gems\{gem-name}\swagger.json`.
+ `--output {file-path}`

Optional. The file the processed swagger JSON is written to. By default it goes to `stdout` (the command line console window).

For more on the `service-api-process-swagger` command, refer to [Cloud Gem Framework Extension Object](cloud-canvas-cgf-service-api-cgf-extension-object.md).

### upload-cloud-gem-portal, upload-portal

Sends up all Cloud Gem Portal content.

The `upload-cloud-gem-portal` command and its `upload-portal` equivalent recognize the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The deployment whose portal content gets uploaded. Omit it and the default deployment is updated.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. The resource group whose portal content gets uploaded. By default, portal content for every resource group is uploaded.
+ `--project`

Optional. Specifies that the project's global portal content is updated rather than the deployment and resource group content.

## Custom Resources

### Custom Resources

Cloud Canvas ships a set of [AWS CloudFormation custom resources] you can drop into the AWS CloudFormation template files for the project, deployment, and resource group. The Lambda function code in the `dev\{game}\AWS\project-code` directory, together with the `ProjectResourceHandler` resource declared in the `dev\{game}\AWS\project-template.json` file, is what implements them. They behave less like fixed entities and more like library routines. Every custom resource carries input and output properties.

Here is a quick rundown of the custom resources.
+ [CognitoIdentityPool](#cloud-canvas-custom-resources-cognito-identity-pool) – Handles Amazon Cognito identity pool resources.
+ [CognitoUserPool](#cloud-canvas-custom-resources-cognito-user-pool) – Handles Amazon Cognito user pool resources.
+ [EmptyDeployment](#cloud-canvas-custom-resources-empty-deployment) – Goes into the `deployment-template.json` when no resource groups are defined.
+ [ResourceGroupConfiguration](#cloud-canvas-custom-resources-resource-group-configuration) – Supplies configuration data for a resource-group's AWS CloudFormation stack resource.
+ [LambdaConfiguration](#cloud-canvas-custom-resources-lambda-configuration) – Supplies configuration data for Lambda function resources and keeps up the Lambda function's execution role.
+ [Helper](#cloud-canvas-custom-resources-helper) – Offers convenience functions for use within templates.
+ [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) – Grants programmatic access to cloud gem functionality you can build cloud-connected game features on.

For how to govern access to resources, refer to [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### CognitoIdentityPool

You place the `Custom::CognitoIdentityPool` resource in the `deployment-access-template.json` file to build and set up Amazon Cognito identity pool resources.

### Input Properties
+ `ConfigurationBucket`

Required. Names the Amazon S3 bucket holding the configuration data.
+ `ConfigurationKey`

Required. The Amazon S3 object key prefix marking where project configuration data sits in the configuration bucket. Setting this makes AWS CloudFormation run the custom resource handler on every operation.
+ `IdentityPoolName`

Required. Names the identity pool.
+ `UseAuthSettingsObject`

Required. Either `true` or `false`. Decides whether the Amazon Cognito identity pool is set up to use the authentication providers created by the `add-login-provider` command.
+ `AllowUnauthenticatedIdentities`

Required. Either `true` or `false`. Decides whether the Amazon Cognito identity pool permits unauthenticated identities. For background on Amazon Cognito's handling of authenticated and unauthenticated identities, refer to [Identity Pools].
+ `Roles`

Optional. Sets the IAM role taken on by authenticated and unauthenticated users. A description of this property appears in [SetIdentityPoolRoles].

### Output Properties
+ `IdentityPoolName`

The identity pool's name (matching the `IdentityPoolName` input property).
+ `IdentityPoolId`

The physical resource name of the identity pool.

### CognitoUserPool

You place the `Custom::CognitoUserPool` resource in the [Player Account Cloud Gem Portal](cloud-canvas-cloud-gem-player-account.md) `resource-template.json` file to build and set up Amazon Cognito user pool resources. This resource lets you add Amazon Cognito user pools and tie them to an Amazon Cognito identity pool.

### Input Properties
+ `PoolName`

Required. Names the user pool.
+ `ConfigurationKey`

Required. The Amazon S3 object key prefix marking where project configuration data sits in the configuration bucket. Setting this makes AWS CloudFormation run the custom resource handler on every operation.
+ `ServiceToken`

Required. The handler for this kind of custom resource.
+ `ClientApps`

Required. A list of client apps to create for the user pool. You must supply at least one.
+ `LambdaConfig`

Optional. A map pairing a Lambda trigger name with a Lambda function ARN. This map gets handed to the Amazon Cognito `CreateUserPool` API on user pool creation and to the Amazon Cognito `UpdateUserPool` API on user pool update.

### Metadata: Linking a User Pool to an Identity Pool

To tie a `Custom::CognitoUserPool` to a `Custom::CognitoIdentityPool`, add an `Identities` section inside the `Metadata CloudCanvas` section, like the example below.

```
"Metadata": {
    "CloudCanvas": {
        "Identities": [
            {
                "IdentityPoolName": "PlayerAccess",
                "ClientApp": "DefaultClientApp"
            }
        ]
    }
}
```

When it sets up the identity pool, the handler for `Custom::CognitoIdentityPool` checks `Custom::CognitoUserPool` resources for this metadata. The `IdentityPoolName` carried in the user pool's metadata has to equal the `IdentityPoolName` in the identity pool's properties. `ClientApp` has to be one of the apps named in the user pool's `ClientApps` property.

### Output Properties
+ `UserPoolName`

The user pool's name.
+ `UserPoolId`

The user pool's ID.
+ `ClientApps`

A list carrying the `ClientId `and `ClientName` of every one of the user pool's client apps.
+ `PhysicalResourceId`

The physical resource ID of the user pool.

### EmptyDeployment

You place the `Custom::EmptyDeployment` resource in the `deployment-template.json` file when no resource groups are defined. It exists to meet the AWS CloudFormation rule that a template declare at least one resource.

This resource takes no input or output properties.

### ResourceGroupConfiguration

You place the `Custom::ResourceGroupConfiguration` resource in the `deployment-template.json` to mark where, in the configuration bucket, the copy of the `resource-template.json` file for a given resource group lives.

### Input Properties
+ `ConfigurationBucket`

Required. Names the Amazon S3 bucket holding the configuration data.
+ `ConfigurationKey`

Required. The Amazon S3 object key prefix marking where the deployment configuration data sits in the configuration bucket.
+ `ResourceGroup`

Required. Names the resource group to be configured.

### Output Properties
+ `ConfigurationBucket`

Names the Amazon S3 bucket holding the configuration data. This always equals the `ConfigurationBucket` input property.
+ `ConfigurationKey`

The Amazon S3 object key prefix marking where the named resource group's configuration data sits in the configuration bucket. This is the input `ConfigurationKey` with the literal `ResourceGroup` and the value of `ResourceGroup` tacked on.
+ `TemplateURL`

The Amazon S3 URL of the resource group's copy of the `resource-template.json` in the configuration bucket. Use this value for the resource group's `TemplateURL` property value.

### LambdaConfiguration

You place the `Custom::LambdaConfiguration` resource in `resource-template.json` files to supply configuration data for Lambda function resources.

### Input Properties
+ `ConfigurationBucket`

Required. Names the Amazon S3 bucket holding the configuration data.
+ `ConfigurationKey`

Required. The Amazon S3 object key prefix marking where configuration data for the resource group sits in the configuration bucket.
+ `FunctionName`

Required. The friendly name of the Lambda function resource being set up.
+ `Settings`

Optional. Values exposed to the Lambda function code.
+ `Runtime`

Required. Names the runtime the Lambda function uses.

### Output Properties
+ `ConfigurationBucket`

Names the Amazon S3 bucket holding the configuration data. This always equals the `ConfigurationBucket` input property.
+ `ConfigurationKey`

The Amazon S3 object key prefix marking where the named function's zipped code sits in the configuration bucket.
+ `Runtime`

The Lambda runtime the function runs on. This always equals the input `Runtime` property value.
+ `Role`

The ID of the Lambda function execution created for this function.

For how the `LambdaConfiguration` custom resource enables Lambda functions to take specified actions on particular project resources, refer to [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### Helper

You place the `Custom::Helper` resource in templates to carry out small tasks akin to those handled by AWS CloudFormation's [Intrinsic Functions].

### Input Properties
+ `Input`

Hands the custom resource handler a JSON object to process.

### Output

What comes out is the processed form of the JSON object supplied through the `Input` property.

### Helper Function

These are the functions the `Helper` resource supports. The resource handler applies the function to the `Input` property value to derive its output.

#### HelperFn::LowerCase

Turns a string into lowercase.

Syntax

```
{ "HelperFn::LowerCase" : "converted-string-value" }
```

**Example**
In the example below, drawn from the `project-template.json` file, `HelperFn::LowerCase` lowercases a stack name.

```
{
    ...
    "Resources": {
    ...
        "Helper": {
            "Type": "Custom::Helper",
            "Properties": {
                "Input": {
                    "LowerCaseStackName": { "HelperFn::LowerCase": { "Ref": "AWS::StackName" } }
                },
                "ServiceToken": ...
            }
        },
    ...
            { "Fn::Join": [ "", [ "arn:aws:s3:::", { "Fn::GetAtt": [ "Helper", "LowerCaseStackName" ] }, "-*" ] ] }
    ...
}
```
