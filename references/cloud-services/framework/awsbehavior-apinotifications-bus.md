# AWSBehaviorAPINotificationsBus

<a id="source-awsbehaviorapinotificationsbus"></a> <a id="source-lambda-service"></a> <a id="source-awslambda-class"></a> <a id="source-awslambdahandler"></a> <a id="source-s3-service"></a> <a id="source-awsbehaviors3upload-class"></a>

The methods below belong to the `AWSBehaviorAPINotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void GetResponse(int responseCode, string responseData) | Fires once the request comes back with a response. The responseCode parameter holds the HTTP response code; the responseData parameter holds the response data, frequently a JSON string. |
| void OnError(string requestBody) | Fires when the API call fails. The requestBody parameter holds the request body. |
| void OnSuccess(string resultBody) | Fires when the API call succeeds. The resultBody parameter holds the request response body. |

### Lambda Service

The Lambda service behavior context reflections bundle a class and an EBus that talk to AWS Lambda.

### AWSLambda Class

Invokes an AWS Lambda function.

**Properties**

| Property | Description |
| --- | --- |
| string functionName | The Cloud Canvas logical function name you intend to invoke. |
| string requestBody | Optional. Names the request parameters handed to the Lambda invocation. |

**Methods**

| Method | Description |
| --- | --- |
| void InvokeAWSLambda() | Invokes the named Lambda function. |

#### AWSLambdaHandler

The methods below belong to the `AWSLambdaHandler` EBus.

**Methods**

| Method | Description |
| --- | --- |
| void OnError(string errorBody) | Fires when the Lambda invocation fails. The errorBody parameter holds whatever came back in the Lambda error response. |
| void OnSuccess(string resultBody) | Fires when the Lambda invocation succeeds. The resultBody parameter holds whatever the Lambda function returned, if anything. |

### S3 Service

The S3 behavior context reflections bundle classes and EBuses that talk to Amazon S3.

### AWSBehaviorS3Upload Class

Sends a local file up to an Amazon S3 bucket.

**Properties**

| Property | Description |
| --- | --- |
| string bucketName | Names the Cloud Canvas logical name for the destination Amazon S3 bucket. |
| string contentType | Names the MIME file type of the file being uploaded. |
| string keyName | Names the destination key for the file. That key is the file name shown in Amazon S3 and has to be unique within the bucket. |
| string localFileName | Names the fully qualified path of the local file being uploaded. |

**Methods**

| Method | Description |
| --- | --- |
| void Upload() | Uploads the file using the specified properties. |
