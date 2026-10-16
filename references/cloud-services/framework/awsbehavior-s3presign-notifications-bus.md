# AWSBehaviorS3PresignNotificationsBus: AWSBehaviorS3PresignNotificationsBus, Utilities, AWSBehaviorHTTP Class

<a id="source-awsbehaviors3presignnotificationsbus"></a> <a id="source-utilities"></a> <a id="source-awsbehaviorhttp-class"></a>

The methods below belong to the `AWSBehaviorS3PresignNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnError(string errorBody) | Fires when the operation fails. The errorBody parameter holds error details returned by Amazon S3. |
| void OnSuccess(string resultBody) | Fires when the operation succeeds. The resultBody parameter holds the presigned URL returned by Amazon S3. |

### Utilities

The utility classes and EBuses deliver functionality for HTTP, JSON, URL, and string operations.

### AWSBehaviorHTTP Class

A basic general-purpose HTTP `GET` request is what the `AWSBehaviorHTTP` class carries out. Use it to fetch any webpage or presigned URL.

**Properties**

| Property | Description |
| --- | --- |
| string URL | The URL to get. |

**Methods**

| Method | Description |
| --- | --- |
| void Get() | Gets the URL named by the URL property. |
