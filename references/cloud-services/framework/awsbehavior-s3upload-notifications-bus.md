# AWSBehaviorS3UploadNotificationsBus: AWSBehaviorS3UploadNotificationsBus, AWSBehaviorS3Download Class

<a id="source-awsbehaviors3uploadnotificationsbus"></a> <a id="source-awsbehaviors3download-class"></a>

The methods below belong to the `AWSBehaviorS3UploadNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnError(string errorBody) | Fires when the file upload fails. The errorBody parameter holds the error details Amazon S3 returned, if any. |
| void OnSuccess(string resultBody) | Fires when the file upload succeeds. The resultBody parameter holds whatever Amazon S3 returned, if anything. |

### AWSBehaviorS3Download Class

Pulls a file down from an Amazon S3 bucket onto the local file system.

**Properties**

| Property | Description |
| --- | --- |
| string bucketName | Names the Cloud Canvas logical name for the Amazon S3 source bucket. |
| string keyName | Names the key name (the file name) of the Amazon S3 source file. |
| string localFileName | Names the fully qualified path where the downloaded file is written. |

**Methods**

| Method | Description |
| --- | --- |
| void Download() | Downloads the file using the specified properties. |
