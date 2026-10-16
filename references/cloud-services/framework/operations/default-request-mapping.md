# Operations: Operations, Publishing Your Api, Resources, Security ..., Overview, Operations, Default Request Mapping, Default Response Mapping

<a id="source-operations-publishing-your-api-resources-security-"></a> <a id="source-overview"></a> <a id="source-operations"></a> <a id="source-operations-1"></a> <a id="source-default-request-mapping"></a> <a id="source-default-response-mapping"></a>

Several separate operations may be carried out by a cloud gem's service API. Operations are declared in the `swagger.json` file by dropping operationObject instances into a pathItemObject. For every operation, the input data it needs and the output data it returns can both be spelled out. That input may take in path, query, and body parameters. To read more about using swagger to declare APIs, see the Swagger specification.

Requests are routed by API Gateway to the cloud gem's Lambda function. Uploading the cloud gem's resources to AWS triggers processing of the cloud gem's `swagger.json` file. From that processing come the request and response mappings API Gateway uses to invoke the cloud gem's Lambda function. The `[`x-amazon-cloud-canvas-lambda-dispatch`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cgf-extension-object.md)` extension objects in the `swagger.json` file govern that configuration.

The `ServiceLambda` AWS Lambda function resource is where service API operations are carried out. That Lambda function's code comes out of the cloud gem's `lambda-function-code` directory. A service request dispatch module is supplied by the Cloud Gem Framework. The [Request Execution](request-execution.md) section has more.

Both request and upload processing are depicted in the diagram below.

**Topics**
+ [Default Request Mapping](default-request-mapping.md)
+ [Default Response Mapping](default-request-mapping.md)
+ [Request Execution](request-execution.md)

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

You can supersede these defaults by naming the module and/or function properties of an `x-amazon-cloud-canvas-lambda-dispatch` extension object. The [Cloud Gem Framework Extension Object](../cloud-gem-framework-extension-object.md) topic has more.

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
