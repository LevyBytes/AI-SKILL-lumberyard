# Operations: Request Execution, Error Handling

<a id="source-request-execution"></a> <a id="source-error-handling"></a>

The Cloud Gem Framework ships with built-in support for service API Lambda functions written in Python. Node.js and Java Lambda functions get no built-in support. To back those languages, write the Lambda function handler so it reads the `module` and `function` properties on the event object the Lambda function supplies. You may also have to override the defaults generated for the `[`x-amazon-cloud-canvas-lambda-dispatch`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cgf-service-api-cgf-extension-object.md)` `module` and `function` properties while the `swagger.json` file is processed.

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

A `ClientError` class comes in the `errors.py` file. Extending `RuntimeException`, that class guarantees the error message is prefixed with `Client Error:`. This sets off an `HTTP 400` response from API Gateway as [Default Response Mapping](default-request-mapping.md) describes.

Whenever other exceptions surface during processing, a generic `Internal Service Error` message goes to the client.


Prerequisites: [owning command, object or section context](default-request-mapping.md).
