# AWSBehaviorS3DownloadNotificationsBus: AWSBehaviorS3DownloadNotificationsBus, AWSBehaviorS3Presign Class

<a id="source-awsbehaviors3downloadnotificationsbus"></a> <a id="source-awsbehaviors3presign-class"></a>

The methods below belong to the `AWSBehaviorS3DownloadNotificationsBus`.

**Methods**

| Method |  |
| --- | --- |
| void OnError(string errorBody) | Fires when the file download fails. The errorBody parameter holds error details returned by Amazon S3. |
| void OnSuccess(string resultBody) | Fires when the file download succeeds. The resultBody parameter holds information returned by Amazon S3. |

### AWSBehaviorS3Presign Class

Produces a presigned URL for a given Amazon S3 file. Such a URL can be shared and grants authenticated access to that file.

**Properties**

| Property | Description |
| --- | --- |
| string bucketName | Names the Cloud Canvas logical name for the target S3 bucket. |
| string keyName | Names the key name (the file name) of the target Amazon S3 file. |
| string requestMethod | The HTTP method to generate for the URL. Valid strings are PUT, POST, DELETE, and GET. |

**Methods**

| Method | Description |
| --- | --- |
| void Presign() | Produces a presigned URL for the named Amazon S3 file. |
