# Cloud Gem Framework And Resource Manager Versioning, Cloud Gem Framework Extension Object, Cross Gem Communication

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Cloud Gem Framework and Resource Manager Versioning; Cloud Gem Framework Extension Object; Cross\-Gem Communication.

## Cloud Gem Framework and Resource Manager Versioning

### Cloud Gem Framework and Resource Manager Versioning

To smooth the move of a project from one release of the Cloud Gem Framework and the **Cloud Canvas Resource Manager** to the next, Lumberyard ships a versioning system. That versioning system brings these benefits:
+ Separate versions are possible for individual cloud gems.
+ A cloud gem can declare which Lumberyard version it is compatible with.
+ Directory layouts that accommodate versioning back both the resource manager and the Cloud Gem Framework.
+ Several versions of the Cloud Gem Framework and the resource manager can be offered by Lumberyard at once.
+ Lumberyard can keep innovating while still backing gems tied to older framework releases.

The discussion here covers these shifts from an architectural angle. Step-by-step guidance for moving existing projects and gems onto versioning lives in [Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework](cloud-canvas-cgf-updating-projects-gems.md).

### Versioning Convention

A trimmed-down form of [semantic versioning] is what Lumberyard gems follow, expressing version numbers as *major*.*minor*.*revision*. Any change that would stop earlier code from working bumps the major version in Lumberyard, including anything that breaks code or configuration sitting outside the Cloud Gem Framework's direct control.

A fresh code base in a new `\dev\Gems\CloudGemFramework\vN` directory ships with each major version change, where `N` stands for the major version number.

The code inside the `\dev\Gems\CloudGemFramework\vN` directory is swapped out by minor updates. For an unspecified stretch before they are dropped from the release, earlier major versions of the framework keep shipping alongside Lumberyard.

### Multiple Versions of the Cloud Gem Framework Gem

Several versions of the Cloud Gem Framework Gem can live side by side thanks to the reworked directory structure introduced in Cloud Gem Framework 1.0.0. The gem's implementation shifted out of the `\dev\Gems\CloudGemFramework\` directory and into the `\dev\Gems\CloudGemFramework\v<N>\` directory. The idea is that every nonbreaking change lands in the `v<Current>` directory. As soon as breaking changes arrive, a `v<Next>` directory is spun up to hold the revised implementation. Whatever sits in `v<Current>` either stays as it was or receives only nonbreaking updates. This way a gem can carry, say, distinct `gem.json` files in its `v1` and `v2` directories. That arrangement lets the gem call out different versions. Gems housed in subdirectories are supported by Lumberyard's build and project configuration tools.

**Note**
Gems may now sit outside `\Gems\<gem-name>` as far as the **Cloud Canvas Resource Manager** is concerned. The `--gem` option on the [resource-group add](cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-add) `lmbr_aws resource-group add` command now accepts an optional value naming the gem directory path. That directory path may be either relative to the present working directory or a full path.

### Applying Framework Updates to a Project

Each time Lumberyard puts out a new major framework version, the choice of when to switch off the old framework version and when to switch on the new one is yours.

Replacing the framework configuration in the `CloudGemFramework\vN` directory when a minor version ships will trigger errors. Those errors show up in the console as you load your project into Lumberyard Editor.

Once the new version has been found and switched on, what comes next is bringing the project's AWS infrastructure in line with what the new framework version calls for. Whether an upgrade is required gets detected by the `lmbr_aws` tool and the Cloud Canvas Resource Manager, which read the project's current framework version from two spots: the `local-project-settings.json` file and the project's Amazon S3 configuration bucket. Should either value fail to match the framework version exactly, the command bails out with an error and does nothing.

Bring your project infrastructure up to date with the `lmbr_aws project update-framework-version` command. Whenever the `update-framework-version` command spots a framework version change, it carries out the following:

1. Runs the `before_project_framework_version_change(hook, from_version, to_version)` hook method inside plugin `update.py` modules.

1. Brings the project stack up to date.

1. Runs the `after_project_framework_version_change(hook, from_version, to_version)` hook method inside plugin `update.py` modules.

1. Writes the new framework version into the `local-project-settings.json` file and into the project configuration bucket on Amazon S3.

Only after every hook has fired successfully and all updates have finished does the project's framework version get updated.

### Update Deployments Manually

Deployment, deployment access, and resource group stacks are never touched by the `lmbr_aws project update-framework-version` command. Although the update hooks may alter resource templates, Lambda code, and other items, you have to carry out every deployment, deployment access, and resource group stack update on your own once the `project update-framework-version` command has finished.

So that custom tools can cope with old stacks, the framework version that applies to a stack is surfaced through the `FrameworkVersion` template parameter. When that parameter is absent, a tool should treat the stack as predating framework version 1.1.0.

For a major version change, Lumberyard tools (`lmbr_aws` among them) are allowed to refuse to operate on any stack not yet updated. For minor version changes, though, the tools should keep working with deployment and resource group stacks that remain un-updated.

Bring the deployment stack (along with every resource group stack under it) up to date with the `lmbr_aws` [deployment update](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-upload) command. The deployment access stack is updated with the [deployment update-access](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-update-access) command.

### Resource Manager Merged into the Cloud Gem Framework Gem

As of Lumberyard 1.10, the Cloud Gem Framework Gem absorbed the resource manager's role. To make that work and to let the resource manager be versioned, the contents of the `\dev\tools\lmbr_aws\` directory relocated to the `dev\Gems\CloudGemFramework\v<N>\ResourceManager\` directory, apart from these exceptions:
+ The `cli.py` and `gui.py` modules still sit in the `\dev\tools\lmbr_aws\` directory. The `lmbr_aws.cmd` file and the resource manager UI inside Lumberyard Editor load these modules. They figure out the current project by reading the `\dev\bootstrap.cfg` file. Next they read the project's `\dev\project_name\gems.json` file to pull the `Version` value for `CloudGemFramework`. With that, the modules hand the request off to the matching `cli.py` or `gui.py` module for the named framework version. Should no framework version be switched on, a warning that the gem needs to be enabled is shown.
+ The `RunAllTests.cmd`, `cleanup.cmd`, and the Python module files supporting them still reside in the `dev\Tools\lmbr_aws\test\` directory. The `RunAllTests.cmd` file was reworked to run tests out of the `CloudGemFramework\v<N>\` directory. With every new release, that file will be revised to cover all framework versions.

### Global Project Code Directories and Project Templates

With Cloud Gem Framework 1.0.0 (Lumberyard version 1.10), the project code directories and project templates were also reworked to back versioning.

### Project Code Directories

Earlier on, the `\<project>\AWS\project-code` directory carried code for these Lambda functions:
+ `ProjectPlayerAccessTokenExchangeHandler`
+ `ProjectResourceHandler`
+ `ProjectServiceLambda`

This Lambda code used to be copied out of the `\dev\tools\lmbr_aws\AWSResourceManager\default-project-content\project-code` directory at the time the project was created.

That code now lives in the `\Gems\CloudGemFramework\vN\AWS\lambda-code\` directory, split into subdirectories by Lambda function.

**Note**
Injecting code into the project Lambda function by way of a `<gem>\AWS\project-code` or a `resource-group\<resource-group>\project-code` directory is no longer supported.

### Project Templates

These template files relocated to the `\Gems\CloudGemFramework\vN\ResourceManager\resource_manager\templates` directory.
+ `deployment-access-template.json`
+ `deployment-template.json`
+ `project-template.json`

Whenever the framework updates a stack, these templates serve as the base from which the project's real templates are built. After that it pushes the templates up to AWS CloudFormation.

**Note**
Beginning with Lumberyard 1.10, extension files let you tack resources onto each of these templates. The [Template Extension Files](cloud-canvas-resource-definitions.md#cloud-canvas-template-extension-files) topic has more.

### Sharing Code

A service API is added to a resource group by the `lmbr_aws cloud-gem-framework` [add-service-api-resources](cloud-canvas-command-line-cgf.md#cloud-canvas-command-line-cgf-add-service-api-resources) command. Before Lumberyard version 1.10, it copied the service Lambda code that dispatches service API calls out of the `CloudGemFramework\AWS\resource-manager-code\default-resource-group-content\lambda-function-code` directory and into the resource group's `lambda-function-code` directory.

A general purpose code sharing mechanism arrived with version 1.10. It lets you ship one copy of the service API dispatch code across every Lambda function that needs it. The [Using Shared Code](cloud-canvas-cgf-shared-code.md) topic has more.

## Cloud Gem Framework Extension Object

### Cloud Gem Framework Extension Object

Tools such as the Cloud Gem Framework and API Gateway are permitted by the swagger specification to declare [extension objects]. Through these objects, the `swagger.json` file can hand custom configuration data to the tool. `x-amazon-cloud-canvas-lambda-dispatch` is the extension object the Cloud Gem Framework relies on. Setting up API Gateway for use with an AWS Lambda function is made simpler by this extension object.

The `x-amazon-cloud-canvas-lambda-dispatch` object is allowed inside any of these swagger objects.
+ [swagger object] – Establishes the defaults across every path and operation.
+ [path item object] – Establishes the defaults for the path's operations and supersedes whatever the parent swagger object set.
+ [operation object] – Fixes values for the operation and supersedes the defaults inherited from the parent path and swagger objects.

These are the properties the `x-amazon-cloud-canvas-lambda-dispatch` object accepts:
+ **`lambda`** – The ARN of the Lambda function the operation calls.
+ **`module`** – Names the module that holds the service function handling the request.
+ **`function`** – Names the function that handles the request. To call your code when a request arrives, the dispatch module inside the Lambda function reads the `function` and `module` properties. The [Upload Processing](#cloud-canvas-cgf-service-api-cgf-extension-object-upload-processing) section ahead covers the dispatch module.
+ **`additional-properties`** – An object whose properties get folded into the generated `x-amazon-apigateway-integration` object covered in the next section.
+ **`additional-request-template-content`** – A string dropped into the generated `application/json` [request template], which the next section covers.
+ **`additional-response-template-content`** – An object naming extra content that is dropped into the generated `application/json` [response template]. The next section covers this template. The properties `200`, `400`, and `500` are accepted. These line up with the successful (200) and error (400 and 550) responses.

The API Gateway documentation goes deeper on [mapping templates].

### Upload Processing

The `x-amazon-cloud-canvas-lambda-dispatch` extension objects in the `swagger.json` file are handled before that file goes up to API Gateway. Out of that come the extension objects that wire API Gateway to call your cloud gem's AWS Lambda function.

A good deal of the `x-amazon-apigateway-integration` extension object's complexity, and flexibility, is tucked away by the `x-amazon-cloud-canvas-lambda-dispatch` object and its processing. A clear and recommended mapping to the API operations implemented inside Lambda functions is what the Cloud Gems Framework offers. API Gateway carries plenty of other features that can be enormously handy when you have to match an API built elsewhere or use API Gateway to proxy an existing backend.

The full strength of the `x-amazon-apigateway-integration` object is still available to you in your cloud gem API operations. Placing that object inside the operation objects of your `swagger.json` file causes the processing described here to be bypassed for that operation.

**Note**
You can also run the `swagger.json` file through the `lmbr_aws cloud-gem-framework service-api-process-swagger` command.

At a bare minimum, the swagger object may carry an `x-amazon-cloud-canvas-lambda-dispatch` object holding a Lambda property. You can either let each operation's module and function be worked out on their own, or spell them out with `x-amazon-cloud-canvas-lambda-dispatch` objects.

The default `swagger.json` file that ships with the Cloud Gem Framework holds the `x-amazon-cloud-canvas-lambda-dispatch` object below. The `$ServiceLambdaArn$` string gets swapped for the `ServiceLambdaArn` `SwaggerSettings` property value supplied in the `ServiceApi` resource definition.

```
"x-amazon-cloud-canvas-lambda-dispatch": {
    "lambda": "$ServiceLambdaArn$"
}
```

During processing of the `swagger.json` file, an `x-amazon-apigateway-integration` object is attached to every swagger operation object that lacks one. Those objects carry these properties:
+ **`type`** – Set `AWS` to switch on AWS Lambda function integration.
+ **`uri`** – Assemble the Lambda function's URI from the value of the `x-amazon-cloud-canvas-lambda-dispatch` object's `lambda` property.
+ **`credentials`** – An ARN for a role is created by the `Custom::ServiceApi` resource. That role carries a policy spelled out in [Access Control](cloud-canvas-cgf-service-api-security.md#cloud-canvas-cgf-service-api-security-access-control).
+ **`requestTemplates`** – An `application/json` template that drives a request as [Default Request Mapping](cloud-canvas-cgf-service-api-operations.md#cloud-canvas-cgf-service-api-operations-default-request-mapping) describes. Add your own content through the `x-amazon-cloud-canvas-lambda-dispatch` object's `additional-request-template-content` property. With this property you can pass along other values — those defined by the `$context` object, for instance — to the Lambda function. The extra request template content ought to open with a `','` (and, for tidy formatting, open with `',\n '` and put `',\n '` between properties).
+ **`responses`** Specifies – `application/json` templates for the 200 (success), 400 (client error), and 500 (service error) responses, as [Default Response Mapping](cloud-canvas-cgf-service-api-operations.md#cloud-canvas-cgf-service-api-operations-default-response-mapping) describes. The 400 and 500 responses get folded into the swagger responses object. You should, however, define a 200 response naming a scheme that describes the data the operation hands back.
+ Extra properties named by the `x-amazon-apigateway-integration-properties` property.

## Cross\-Gem Communication

### Cross-Gem Communication

Through the cross-communication feature, cloud gems can hand their API operations to one another and draw on each other's backend services. For instance, Lumberyard's [Player Account Cloud Gem](cloud-canvas-cloud-gem-player-account.md) offers a banned-player service that the [Leaderboard Cloud Gem](cloud-canvas-cloud-gem-leaderboard.md) leans on to curb fraudulent scores. Cloud gem cross-communication can also fan out a single event so that several gems hear about it.

Pulling off cross-gem communication means defining, implementing, and consuming a [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md) web service interface.

**Topics**
+ [Defining an Interface](#cloud-canvas-cgf-service-api-cross-gem-communication-defining-an-interface)
+ [Implementing an Interface](#cloud-canvas-cgf-service-api-cross-gem-communication-implementing-an-interface)
+ [Using an Interface](#cloud-canvas-cgf-service-api-cross-gem-communication-using-an-interface)

### Defining an Interface

Declaring a Cloud Gem Framework service interface is done by writing a `interface-name_interface-version.json` file in the swagger API definition format (otherwise known as the [OpenAPI Specification]). That file then goes into the `lumberyard_version\dev\Gems\gem-name\AWS\api-definition` directory. A Lumberyard example sits at the `lumberyard_version\dev\Gems\CloudGemPlayerAccount\AWS\api-definition\banplayer_1_0_0.json` file.

The interface's complete name takes the shape `gem-name_interface-name_interface-version`. Three parts make up the `interface-version` number. It abides by the [Semantic Versioning 2.0.0] standard, except an underscore (`_`) stands in for the period (`.`). Whenever your interface definition shifts, raise its version number per that standard.

As the directory service maps the interface endpoints that are available onto client requests for endpoints, the interface version is factored in. That allows clients built against an older minor version of an interface to call its newer minor versions.

Laying out paths, operations, and data formats for the interface follows the swagger specification exactly as any other swagger definition would.

### Implementing an Interface

To carry out an interface, a gem's `swagger.json` file puts an `x-cloud-gem-framework-interface-implementation` extension object inside a path object. That interface implementation object carries these properties:
+ `interface` – The complete interface name (`gem-name.interface-name-interface-version`) of the interface being carried out.
+ `module` – Names the Python module directory that holds the API implementation. When left out, the complete interface name is used instead. That directory holds the child modules whose functions are named as the interface definition dictates.

The referenced interface definition and the gem's swagger definition are stitched together before they go up to configure Amazon API Gateway. In effect, the path objects from the interface definition are slotted in as child paths under the path object that declares the interface implementation extension object. To keep them from clashing with definitions from the gem's swagger definition or other interfaces, the data definitions in each interface receive a distinct prefix.

Suppose, for example, the gem's `swagger.json` file holds the following:

```
{
     ...
     "paths": {
           "/foo": {
                "x-cloud-gem-framework-interface-implementation": {
                      "interface": "ExampleGem_ExampleInterface_1_0_0"
                }
           },
           "/bar": {
                "get": ...
           }
     },
     "definitions": {
           "Bar": ...
     }
}
```

And the interface definition holds this:

```
{
    ...
    "paths": {
        "/aaa":{ "get": { ... "$ref": "#/definitions/ExampleData" ... } }
        "/bbb": ...
    },
    "definitions": {
        "ExampleData": ...
    }
}
```

The swagger that results looks roughly like this:

```
{
    ...
    "paths": {
        "/foo/aaa": { "get": { ... "$ref": "#/definitions/ExampleGem_ExampleInterface_1_0_0.ExampleData" ... } }
        "/foo/bbb": ...
        "/bar": {
            "get": ...
        }
    },
    "definitions": {
        "Bar": ...,
    	"ExampleGem_ExampleInterface_1_0_0.ExampleData": ...
    }
}
```

For now, you have to wire the interface into the service code by hand, though tooling to ease the implementation is slated for a later release.

Carry out the interface with the same `@service.api` annotated methods you use for other [service API operations](cloud-canvas-cgf-service-api-operations.md#cloud-canvas-cgf-service-api-operations-request-execution). To build the API, the functions in your modules have to carry the names dictated by the [`x-amazon-cloud-canvas-lambda-dispatch`](cloud-canvas-cgf-service-api-cgf-extension-object.md) extension object. Override those defaults by dropping `x-amazon-cloud-canvas-lambda-dispatch` extension objects that carry module and function properties into your interface definition.

Since the preceding example didn't lean on extension objects to override the defaults, the code that carries out the interface would be laid out like this:

```
api\
    __init__.py
    bar.py
        def get …
    foo_aaa.py
        def get …
    foo_bbb.py
    …
```

**Note**
For now, naming the interface's `path` parameter inside the gem swagger file isn't supported. Declare that `path` parameter within the interface swagger definition file rather than there.

### Using an Interface

From within AWS Lambda functions, invoking the API operations your interface declares is a simple matter.

**To use an Interface in a Lambda function**

1. Name the interface in the [Custom::LambdaConfiguration](cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) resource definition's `Services` property, as the example below shows:

```
   "ServiceLambdaConfiguration": {
        "Type": "Custom::LambdaConfiguration",
        "Properties": {
              "Services": [
                   {
                       "InterfaceId": "ExampleGem_ExampleInterface_1_0_0",
                       "Optional": "False"
                   },
                   ...
              ],
              ...
        ",
        ...
   },
   ```

Whether the named interface has to be present is governed by the `Optional` property. When `Optional` is `False` and no gem supplies the named interface, the deployment fails.

1. Out of your Lambda function code, fetch a client for the service. Here is how:

1. Pull the interface's service URL with the `cgf_lambda_settings.get_service_url` function.

1. Hand that URL to the `cgf_service_client.for_url` function, as the example below shows:

```
   import cgf_service_client
   import cgf_lambda_settings
   import boto3
   interface_url = cgf_lambda_settings.get_service_url("ExampleGem_ExampleInterface_1_0_0")
   service_client = cgf_service_client.for_url(interface_url, verbose=True, session=boto3._get_default_session())
   result = service_client.navigate('aaa').GET();
   ```

Cloud Canvas sees to it that the Lambda function is permitted to call the service endpoints.
