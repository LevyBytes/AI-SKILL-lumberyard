# Custom Resources

<a id="source-metadata-linking-a-user-pool-to-an-identity-pool"></a> <a id="source-output-properties-1"></a> <a id="source-emptydeployment"></a> <a id="source-resourcegroupconfiguration"></a> <a id="source-input-properties-2"></a> <a id="source-output-properties-2"></a> <a id="source-lambdaconfiguration"></a>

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


Prerequisites: [owning section or bus context](cognito-identity-pool.md).
