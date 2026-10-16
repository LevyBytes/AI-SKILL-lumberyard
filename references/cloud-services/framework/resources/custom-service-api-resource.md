# Resources: Custom::ServiceApi Resource

<a id="source-customserviceapi-resource"></a>

The Cloud Gem Framework supplies the handler for the `Custom::ServiceApi` AWS CloudFormation resource. As needed, that handler builds, updates, and tears down API Gateway REST API, operation, deployment, and stage resources.

`ServiceApi` resource definitions take the following parameters:

```
{
    "Resources": {
        ... 
        "ServiceApi": {
            "Type": "Custom::ServiceApi", 
            "Properties": {
                "ServiceToken": { "Ref": "ProjectResourceHandler" }, 
                "ConfigurationBucket": { "Ref": "ConfigurationBucket" }, 
                "ConfigurationKey": { "Ref": "ConfigurationKey" }, 
                "CacheClusterSize": { "Ref": "ServiceApiCacheClusterSize" }, 
                "CacheClusterEnabled": { "Ref": "ServiceApiCacheClusterEnabled" }, 
                "MethodSettings": { ... }, 
                "SwaggerSettings": {
                    "ServiceLambdaArn": { "Fn::GetAtt": [ "ServiceLambda", "Arn" ] }
                }
            },
            ...
```

`ServiceToken`
Points to the Lambda function that runs the custom resource handler.

`ConfigurationBucket`
Points to the bucket holding the uploaded `swagger.json` file.

`ConfigurationKey`
Points to the spot in the bucket where the `swagger.json` file lands.

`CacheClusterSize`
Hands over the API Gateway [cacheClusterSize] value as you create or update the API Gateway stage.

`CacheClusterEnabled`
Hands over the API Gateway [cacheClusterEnabled] value as you create or update the API Gateway stage.

`MethodSettings`
Not implemented.

`SwaggerSettings`
Supplies values you slot into the uploaded `swagger.json` file before it reaches API Gateway. You could, for instance, drop `$ServiceLambdaArn$` into the `swagger.json` file to pull in the value of the `SwaggerSettings` `ServiceLambdaArn` property.

The following settings get defined for you automatically:

`ResourceGroupName`
Names the resource group in which the `ServiceApi` resource is defined.

`DeploymentName`
Names the deployment the `ServiceApi` resource sits in.

`RoleArn`
The ARN of the role granting API Gateway leave to invoke the `ServiceLambda` (or whatever other permissions the [Cloud Canvas Resource Manager Security System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-rm-security.md) sets up).

`Region`
The AWS [region] housing the RESTful API.

`RestApiResourceName`
The name applied to the API Gateway REST API resource. API Gateway pulls this value from the swagger [infoObject] `title` property (set to `$RestApiResourceName$` in the default `swagger.json` file). It is the resource group's stack name with the `ServiceApi` logical resource ID tacked on (usually `-ServiceApi`).


Prerequisites: [owning command, object or section context](overview.md).
