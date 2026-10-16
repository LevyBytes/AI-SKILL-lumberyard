# Custom Resources: Custom Resources, CognitoIdentityPool, Input Properties, Output Properties, CognitoUserPool

<a id="source-custom-resources"></a> <a id="source-custom-resources-1"></a> <a id="source-cognitoidentitypool"></a> <a id="source-input-properties"></a> <a id="source-output-properties"></a> <a id="source-cognitouserpool"></a> <a id="source-input-properties-1"></a>

Cloud Canvas ships a set of [AWS CloudFormation custom resources] you can drop into the AWS CloudFormation template files for the project, deployment, and resource group. The Lambda function code in the `dev\{game}\AWS\project-code` directory, together with the `ProjectResourceHandler` resource declared in the `dev\{game}\AWS\project-template.json` file, is what implements them. They behave less like fixed entities and more like library routines. Every custom resource carries input and output properties.

Here is a quick rundown of the custom resources.
+ [CognitoIdentityPool](cognito-identity-pool.md) – Handles Amazon Cognito identity pool resources.
+ [CognitoUserPool](cognito-identity-pool.md) – Handles Amazon Cognito user pool resources.
+ [EmptyDeployment](metadata-linking-a-user-pool-to-an-identity-pool.md) – Goes into the `deployment-template.json` when no resource groups are defined.
+ [ResourceGroupConfiguration](metadata-linking-a-user-pool-to-an-identity-pool.md) – Supplies configuration data for a resource-group's AWS CloudFormation stack resource.
+ [LambdaConfiguration](metadata-linking-a-user-pool-to-an-identity-pool.md) – Supplies configuration data for Lambda function resources and keeps up the Lambda function's execution role.
+ [Helper](input-properties.md) – Offers convenience functions for use within templates.
+ [Cloud Gem Framework Service API](../framework/cloud-gem-framework-service-api/cloud-gem-swagger-api-descriptions.md) – Grants programmatic access to cloud gem functionality you can build cloud-connected game features on.

For how to govern access to resources, refer to [Controlling Access to Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md).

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

You place the `Custom::CognitoUserPool` resource in the [Player Account Cloud Gem Portal](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account.md) `resource-template.json` file to build and set up Amazon Cognito user pool resources. This resource lets you add Amazon Cognito user pools and tie them to an Amazon Cognito identity pool.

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
