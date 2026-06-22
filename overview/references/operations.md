# Operations, Publishing Your Api, Resources, Security ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Operations; Publishing Your API; Resources; Security; Using Shared Code.

## Operations

### Operations

Several separate operations may be carried out by a cloud gem's service API. Operations are declared in the `swagger.json` file by dropping operationObject instances into a pathItemObject. For every operation, the input data it needs and the output data it returns can both be spelled out. That input may take in path, query, and body parameters. To read more about using swagger to declare APIs, see the Swagger specification.

Requests are routed by API Gateway to the cloud gem's Lambda function. Uploading the cloud gem's resources to AWS triggers processing of the cloud gem's `swagger.json` file. From that processing come the request and response mappings API Gateway uses to invoke the cloud gem's Lambda function. The [`x-amazon-cloud-canvas-lambda-dispatch`](cloud-canvas-cgf-service-api-cgf-extension-object.md) extension objects in the `swagger.json` file govern that configuration.

The `ServiceLambda` AWS Lambda function resource is where service API operations are carried out. That Lambda function's code comes out of the cloud gem's `lambda-function-code` directory. A service request dispatch module is supplied by the Cloud Gem Framework. The [Request Execution](#cloud-canvas-cgf-service-api-operations-request-execution) section has more.

Both request and upload processing are depicted in the diagram below.

**Topics**
+ [Default Request Mapping](#cloud-canvas-cgf-service-api-operations-default-request-mapping)
+ [Default Response Mapping](#cloud-canvas-cgf-service-api-operations-default-response-mapping)
+ [Request Execution](#cloud-canvas-cgf-service-api-operations-request-execution)

### Default Request Mapping

A JSON object carrying out the request operation is handed to the Lambda function. As the skeletal syntax below shows, that JSON object holds the module and function name along with the operation's parameters.

```
{
  "module": "<module-name>",
  "function": "<function-name>",
  "parameters": {
    "<parameter-name>": <parameter-value>,
    ...
  }
}
```

The operation path is what the default module name is derived from. A path such as `/player/{id}/highscores` yields a module name like `player_highscores`. Path parameters are left out. Both `/player` and `/player/{id}` resolve to the module name `player`. There the module's handler function can read whether an `id` parameter value exists to settle on the right behavior. The path `/` (along with `/{param}`) maps to the module name `root`.

The default function name matches the operation name, such as `GET`, `POST`, or `PUT`.

You can supersede these defaults by naming the module and/or function properties of an `x-amazon-cloud-canvas-lambda-dispatch` extension object. The [Cloud Gem Framework Extension Object](cloud-canvas-cgf-service-api-cgf-extension-object.md) topic has more.

The `swagger.json` file's parameter definitions are where parameter names originate. Path, query, and body are all supported parameter types.

### Default Response Mapping

The Lambda function passes its value back to the client wrapped in a JSON object like the one below.

```
{
  "result":<lambda-return-value>
}
```

Should the Lambda function bail out with an error (by raising an unhandled exception, say), it returns the JSON object in the form below.

```
{
  "errorMessage":"<error-message>",
  "errorType":"<error-type>"
}
```

Should the Lambda function's error message lead off with the text `Client Error:`, the client receives an `HTTP 400` response. Both the `errorMessage` and the `errorType` properties that came back from the Lambda function are relayed onward to the client.

Should the Lambda function's error message lead off with something other than `Client Error:`, or arrive empty, the client receives an `HTTP 500` response instead. As a safeguard, whatever `errorMessage` reaches the client reads *An internal server error has occurred* every time, with `errorType` set to `ServiceError`. Keeping the exception message out of the client's hands is the goal here, because exposing it might give an attacker leads toward exploits in how your service is built.

For both the `HTTP 400` and `HTTP 500` cases, nothing else (a stack trace, for example) reaches the client; this too is a security measure.

### Request Execution

The Cloud Gem Framework ships with built-in support for service API Lambda functions written in Python. Node.js and Java Lambda functions get no built-in support. To back those languages, write the Lambda function handler so it reads the `module` and `function` properties on the event object the Lambda function supplies. You may also have to override the defaults generated for the [`x-amazon-cloud-canvas-lambda-dispatch`](cloud-canvas-cgf-service-api-cgf-extension-object.md) `module` and `function` properties while the `swagger.json` file is processed.

A `service.py` module file comes ready for you inside the service's AWS Lambda function. That module's `dispatch` function reads the `module` and `function` properties of the `event` object to route the request to the service code you supply. The request mapping that configures API Gateway is what sets those properties.

Drop your service code into your resource group's `lambda-function-code\api` directory. To load the modules out of that directory, the dispatcher relies on `importlib.import_module`. When the named function carries the `@service.api` decorator, the dispatcher calls that module's function, as the example below shows.

```
import service

@service.api
def post(request, submission, user_id):
    ...
```

A `dispatch.Request` object is the first argument handed to the function. That `request` object carries these properties.
+ **`event`** – The event object AWS Lambda hands the dispatch handler. What the object holds is decided by the request template. Whatever extra entries the `x-amazon-cloud-canvas-lambda-dispatch` object's `additional-request-template-content` property folds into that template show up here too.
+ **`context`** – The Python [context object] AWS Lambda hands the dispatch handler.

The request object's parameters reach the handler function as keyword arguments (that is, by way of Python `**parameters`).

### Error Handling

A `ClientError` class comes in the `errors.py` file. Extending `RuntimeException`, that class guarantees the error message is prefixed with `Client Error:`. This sets off an `HTTP 400` response from API Gateway as [Default Response Mapping](#cloud-canvas-cgf-service-api-operations-default-response-mapping) describes.

Whenever other exceptions surface during processing, a generic `Internal Service Error` message goes to the client.

## Publishing Your API

### Publishing Your API

Service API operations run on [API Gateway], which ships an open source serverless web application you can stand up as your own developer portal. Standing up a developer portal on API Gateway lets you do the following:
+ Catalog your API operations in a listing.
+ Open the door for programmers to register.
+ Surface documentation that gets programmers up to speed on your API.
+ Give programmers a way to try your API and send feedback.
+ Cultivate a programmer ecosystem.
+ Turn your API into revenue and expand your API product earnings.

For more, see [Generate Your Own API Gateway Developer Portal].

## Resources

### Resources

The resources declared in the cloud gem's [resource-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file are what a cloud gem's service API is built on. These are a cloud gem's central resources:
+ `ServiceAPI` – An AWS CloudFormation custom resource that the Cloud Gem Framework supplies. This resource's handler sets up API Gateway to consume the cloud gem's `swagger.json` file.
+ `ServiceLambda` – An AWS Lambda function carrying out the cloud gem's behavior.
+ `ServiceLambdaConfiguration` – An AWS CloudFormation custom resource that Cloud Canvas Resource Manager supplies and that [configures](cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) the `ServiceLambda` resource.

Drop definitions for these resources into a `resource-template.json` file by running the command below.

```
lmbr_aws cloud-gem-framework add-service-api-resources --resource-group <gem-name>
```

Beyond adding the resources just mentioned, the `add-service-api-resources` command also handles the following:
+ Drops a `swagger.json` file into the cloud gem's AWS directory when one isn't already there.
+ Adds the `ServiceAPI` and `ServiceLambda` resources to the `AccessControl` resource definition's `DependsOn` property. That guarantees AWS CloudFormation handles the `AccessControl` resource only after the `ServiceAPI` and `ServiceLambda` resources have been handled.

Putting the service API resources you add to a `resource-template.json` file to use means pushing those resources up to AWS. To upload them, run the `lmbr_aws resource-group upload` command, run the `lmbr_aws deployment upload` command, or choose **Upload Resources** in the **Resource Manager** feature of Lumberyard Editor.

### Custom::ServiceApi Resource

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
The ARN of the role granting API Gateway leave to invoke the `ServiceLambda` (or whatever other permissions the [Cloud Canvas Resource Manager Security System](cloud-canvas-rm-security.md) sets up).

`Region`
The AWS [region] housing the RESTful API.

`RestApiResourceName`
The name applied to the API Gateway REST API resource. API Gateway pulls this value from the swagger [infoObject] `title` property (set to `$RestApiResourceName$` in the default `swagger.json` file). It is the resource group's stack name with the `ServiceApi` logical resource ID tacked on (usually `-ServiceApi`).

## Security

### Security

Putting APIs out on the Internet means security has to be on your mind. The sound practice is to keep API access narrowed to only those who genuinely need it. Yet some APIs have to be reachable by the game client. Such APIs are open to any game player, and potentially to anyone at all on the Internet.

Across every API, weigh the following:
+ Lean on the access control mechanism covered in the next section to keep API access limited to those who require it.

+ Treat parameter values from the client as untrusted. Confirm the parameter values line up with what you expect before acting on them. Take care when folding parameter values into query strings bound for DynamoDB or other services. The [code injection] topic has more.

+ API Gateway [automatically protects] the systems behind it against distributed denial-of-service (DDoS) attacks, whether they arrive as counterfeit requests (Layer 7) or as SYN floods (Layer 3). That said, it offers no cover against rarer requests that stay under API Gateway's protective thresholds. Those stray requests can still weigh heavily on your operating costs through excessive I/O, or on game performance.

### Access Control

Setting up access control for a service API comes down to fixing three separate sets of permissions:

1. The `execute-api` operation, which API Gateway enforces.

1. The Lambda  function, which AWS Lambda enforces

1. Reaching the cloud gem resource, which the resource's own AWS service enforces (Amazon DynamoDB or Amazon S3, for example.)

For all three, you set up access through the [Cloud Canvas Resource Manager Security](cloud-canvas-rm-security.md) system. That means dropping `Permissions` metadata onto the `ServiceApi` and `ServiceLambda` resource definitions, plus onto the definitions of any resources the `ServiceLambda` code reaches. The diagram below illustrates this:

The permissions `ServiceApi` grants are covered fully in the next section. `ServiceApi` is given leave by `ServiceLambda` to invoke the Lambda function. Other resources hand `ServiceLambda` whatever permissions the Lambda function needs.

### Service API Permissions

Securing service API operations can be done one at a time. You might, for instance, hand out permission to post high scores to the game while reserving permission to delete fraudulent high scores for whoever runs operations.

Out of the box, only valid AWS IAM credentials may run operations. This rides on swagger [security requirement] and [security definitions] objects that get attached to each operation during [upload processing](cloud-canvas-cgf-service-api-cgf-extension-object.md#cloud-canvas-cgf-service-api-cgf-extension-object-upload-processing), unless the swagger operation object already carries a security object. You can point API Gateway at other forms of security, or at none, by placing security objects in swagger object definitions inside your `swagger.json` file.

To hand out permission for running an operation, edit your `resource-template.json` file so it carries metadata on the `ServiceApi` resource definition, as the example below shows.

```
{
    "Resources": {
        ...
        "ServiceApi": {
            "Type": "Custom::ServiceApi",
            "Properties": { ... },
            "Metadata": {
                "CloudCanvas": {
                    "Permissions": [
                        {
                            "AbstractRole": [ "ProjectOwner", "DeploymentOwner" ],
                            "Action": "execute-api:*",
                            "ResourceSuffix": "/*"
                        },
                        {
                            "AbstractRole": "Player",
                            "Action": "execute-api:Invoke",
                            "ResourceSuffix": "/*/POST/score/*"
                        },
                        {
                            "AbstractRole": "DevOps",
                            "Action": "execute-api:Invoke",
                            "ResourceSuffix": "/*/DELETE/score/*"
                        }
                    ]
                }
            }
        }
    ...
}
```

Who is allowed to call the API is settled by the `AbstractRole` property. Cloud Canvas comes with built-in `Player`, `ProjectOwner`, and `DeploymentOwner` roles. Add others as you need them. The `abstract` role named here is tied to a real AWS IAM role through metadata on the role definitions. The [Understanding the Resource Manager Security System](cloud-canvas-rm-security.md) topic has the details.

The Cloud Canvas Resource Manager access control draws on the `Action` and `ResourceSuffix` to build an AWS IAM policy document statement. That process is covered in [Statement Reference of IAM Policies for Executing API in API Gateway].

What a permission lets someone do is set by the `Action` property. To grant permissions to the `Player` abstract role, name the permission `execute-api:Invoke`. That lets the player invoke the API. To grant permissions to the `ProjectOwner` and `DeploymentOwner` abstract roles, name the permission `execute-api:*`. That confers leave to invoke the API and to manage the API's cache. For other roles, lean on your own needs to decide whether a role should be allowed to manage the cache, invoke the API, or do both.

The access control system works out the ARN of the API Gateway REST API resource the action can apply to. From the `Permission` metadata, the `ResourceSuffix` property supplies only the /`stage-name`/`HTTP-VERB`/`resources-path-specifier` portion of the ARN covered in [Statement Reference of IAM Policies for Executing API in API Gateway].

For `ServiceAPI`, the `stage-name` is always `api`. In the `ResourceSuffix` property value you may name either `/api/...` or `/*/...`. A `ResourceSuffix` value of `/api/*` or `/*` confers permissions for every operation on every path of the service API.

## Using Shared Code

### Using Shared Code

A service API is added to a resource group by the `lmbr_aws cloud-gem-framework` [add-service-api-resources](cloud-canvas-command-line-cgf.md#cloud-canvas-command-line-cgf-add-service-api-resources) command. Before Lumberyard version 1.10, it copied the service Lambda code that dispatches service API calls out of the `CloudGemFramework\AWS\resource-manager-code\default-resource-group-content\lambda-function-code` directory and into the resource group's `lambda-function-code` directory.

A general purpose code sharing mechanism arrived in version 1.10. It lets you ship a single copy of the service API dispatch code across every Lambda function that needs it. Put the code you want shared into a subdirectory of a gem's `AWS\common-code` directory. That subdirectory's name becomes the name of the code package.

An `.import` file may sit in a gem's AWS directory or in a project's resource group directory. To signal that the code leans on a set of named packages, the file can go into any of these directories:
+ `lambda-code\<lambda-name>\`
+ `lambda-function-code\`
+ `<lambda-name>-lambda-code\`
+ `resource-manager-code\`
+ `common-code\<package-name>\`

Add dependencies recursively by way of the `common-code\<package-name>\` directory. New to Lumberyard 1.10 is the `lambda-code\<lambda-name>\` directory. The [Lambda Code Directories](cloud-canvas-resource-definitions.md#cloud-canvas-resource-definitions-lambda-code-directory) topic covers that directory.

The`.import` file takes the format below:

```
<gem-name>.<package-name>
<gem-name>.<package-name>
...
```

What the entries in the `.import` file tell the Cloud Gem framework is to pull in the contents of the named gem's `AWS\common-code\<package-name>` directory. For Lambda code, that directory's contents land in the `.zip` file alongside the other Lambda code. As resource manager loads the code named by `sys.path` (Python's default module search path, otherwise `PYTHONPATH`), the `resource-manager-code` directory gets folded into that path.

You will find the service API dispatch code at `Gems\CloudGemFramework\v<N>\AWS\common-code\LambdaService`. Code for reaching injected settings lives in the `Gems\CloudGemFramework\v<N>\AWS\common-code\LambdaSettings` directory.
