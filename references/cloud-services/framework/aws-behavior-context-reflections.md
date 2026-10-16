# AWS Behavior Context Reflections

<a id="source-aws-behavior-context-reflections-lambda-language-support-in-the-cloud-gem-framework"></a> <a id="source-overview"></a> <a id="source-aws-behavior-context-reflections"></a> <a id="source-aws-behavior-context-reflections-1"></a> <a id="source-api-service"></a> <a id="source-awsbehaviorapi-class"></a>

By way of the behavior context, the CloudGemAWSScriptBehaviors gem surfaces AWS services such as [Amazon Cognito], [AWS Lambda], [Amazon S3], and HTTP utilities to script. Sample Lua code for every reflection lives in the `\dev\CloudGemSamples\Scripts` directory. Run the AWSBehaviorExamples level inside the CloudGemSamples project to try the samples out.

### API Service

The API service behavior context reflections bundle a class and an EBus that talk to Amazon API Gateway.

### AWSBehaviorAPI Class

Invokes methods surfaced through the Amazon API Gateway service. The class signs requests correctly, attaching the right credentials to an HTTP request. It also converts Cloud Canvas logical resource names into physical names, which makes it straightforward to pair with other cloud gems.

**Properties**

| Property | Description |
| --- | --- |
| string HTTPMethod | Names the HTTP method used to call the API. The string is specific to each API. Valid strings are: GET, POST, DELETE, PUT, and PATCH. |
| string Query | A standard URL query string for passing parameters to the API. This holds only the query-and-function portion of the URL and looks like player/messages?time=now&lang=eng. |
| string ResourceName | Names the logical resource name of the API to call. Only API Gateway resource names are accepted; supplying other resource types returns an error. |

**Methods**

| Method | Description |
| --- | --- |
| void Execute() | Carries out the HTTP request using the specified properties. |
