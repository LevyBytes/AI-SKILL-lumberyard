# Cloud Gem Framework Extension Object: Cloud Gem Framework Extension Object, Upload Processing

<a id="source-cloud-gem-framework-extension-object"></a> <a id="source-cloud-gem-framework-extension-object-1"></a> <a id="source-upload-processing"></a>

Tools such as the Cloud Gem Framework and API Gateway are permitted by the swagger specification to declare [extension objects]. Through these objects, the `swagger.json` file can hand custom configuration data to the tool. `x-amazon-cloud-canvas-lambda-dispatch` is the extension object the Cloud Gem Framework relies on. Setting up API Gateway for use with an AWS Lambda function is made simpler by this extension object.

The `x-amazon-cloud-canvas-lambda-dispatch` object is allowed inside any of these swagger objects.
+ [swagger object] – Establishes the defaults across every path and operation.
+ [path item object] – Establishes the defaults for the path's operations and supersedes whatever the parent swagger object set.
+ [operation object] – Fixes values for the operation and supersedes the defaults inherited from the parent path and swagger objects.

These are the properties the `x-amazon-cloud-canvas-lambda-dispatch` object accepts:
+ **`lambda`** – The ARN of the Lambda function the operation calls.
+ **`module`** – Names the module that holds the service function handling the request.
+ **`function`** – Names the function that handles the request. To call your code when a request arrives, the dispatch module inside the Lambda function reads the `function` and `module` properties. The [Upload Processing](cloud-gem-framework-extension-object.md) section ahead covers the dispatch module.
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
+ **`credentials`** – An ARN for a role is created by the `Custom::ServiceApi` resource. That role carries a policy spelled out in [Access Control](security.md).
+ **`requestTemplates`** – An `application/json` template that drives a request as [Default Request Mapping](operations/default-request-mapping.md) describes. Add your own content through the `x-amazon-cloud-canvas-lambda-dispatch` object's `additional-request-template-content` property. With this property you can pass along other values — those defined by the `$context` object, for instance — to the Lambda function. The extra request template content ought to open with a `','` (and, for tidy formatting, open with `',\n '` and put `',\n '` between properties).
+ **`responses`** Specifies – `application/json` templates for the 200 (success), 400 (client error), and 500 (service error) responses, as [Default Response Mapping](operations/default-request-mapping.md) describes. The 400 and 500 responses get folded into the swagger responses object. You should, however, define a 200 response naming a scheme that describes the data the operation hands back.
+ Extra properties named by the `x-amazon-apigateway-integration-properties` property.
