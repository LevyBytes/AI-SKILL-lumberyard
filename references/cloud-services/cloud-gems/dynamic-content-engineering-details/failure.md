# Dynamic Content Engineering Details

<a id="source-failure"></a> <a id="source-service-api"></a> <a id="source-using-amazon-cloudfront"></a> <a id="source-enable-the-cloudfront-extension"></a> <a id="source-create-and-upload-cloudfront-key-pairs"></a> <a id="source-invalidate-files-from-cloudfront-edge-caches"></a>

```
EBUS_EVENT(CloudCanvas::DynamicContent::DynamicContentRequestBus, ManifestFailed, bucketName, bucketPrefix, errorStr)
```

### Service API

Via Amazon API Gateway, the Dynamic Content Cloud Gem exposes API calls that the game client uses as well as the Cloud Gem Portal.

The portal's calls are listed in the tables that follow.

****

| Portal API Call | Description |
| --- | --- |
| /service/status GET | Returns the service's status. |
| /portal/info/{file_name} GET | Return detailed information about a specific file. This includes the file's name, staging status, staging start and end dates (optional), and parent (optional). |
| /portal/info/{file_name} DELETE | Request deletion of an existing item from the bucket and table. |
| /portal/content GET | Request the list of files to display in the web portal. |
| /portal/content DELETE | Request to deletion of all content from the bucket and staging table. |
| /portal/content POST | Request alteration of the staging settings on a provided list of files. |

The client's calls are listed in the table below.

****

| Client API Call | Description |
| --- | --- |
| /client/content POST | Request presigned URLs for a list of files, based on the provided version IDs. The active version will be returned if no version ID is specified. Returns the URLs or a failure message. |

### Using Amazon CloudFront

A speedy content delivery network (CDN), Amazon CloudFront builds on S3 to ship data to your customers securely, with low latency and high throughput, for an extra charge. The DynamicContent gem can make use of it. For a deeper look at Amazon CloudFront, read [the Amazon CloudFront documentation].

### Enable the CloudFront extension

Switching on the Amazon CloudFront feature means tacking on the deployment tag `content-distribution` as you create a deployment with **CloudGemDynamicContent** enabled:

lmbr_aws deployment create --deployment {deployment_name} --tags content-distribution

For how to stand up a project stack and a deployment stack from the CloudCanvas command line, read [Using the Cloud Canvas Command Line].

Applying that deployment tag tacks a few extra AWS resources onto your deployment stack, among them an Amazon CloudFront distribution and an S3 bucket. After the feature is on, every signed URL the DynamicContent gem produces is generated through Amazon CloudFront automatically.

### Create and upload CloudFront key pairs

Every AWS account you rely on to mint Amazon CloudFront signed URLs or signed cookies — that is, your trusted signers — needs an active Amazon CloudFront key pair of its own. Pairing DynamicContent with Amazon CloudFront depends on it. To learn how to make your own, read the AWS document [Creating Amazon CloudFront Key Pairs for Your Trusted Signers].

**Note that IAM users have no way to create Amazon CloudFront key pairs. Generating key pairs requires signing in with root credentials. For more on those, read [The AWS Account Root User].**

Once your key pairs are created and downloaded, push your private key up with the CLI command below:

lmbr_aws dynamic-content upload-cf-key --key-path {path_to_private_key} --deployment-name {deployment_to_use}

Your private key is expected to follow the `pk-<accountkey>.pem` naming pattern. It gets stored safely in an S3 bucket named `AccessBucket`.

### Invalidate files from CloudFront edge caches

Out of the box, Amazon CloudFront holds an Amazon S3 response in cache for 24 hours. When a request reaches an edge location that already served the Amazon S3 response inside that window, Amazon CloudFront returns the cached copy even though you've since changed the content in Amazon S3. The upshot is that you can receive stale content after uploading files under the same names.

As you refresh content, clear the cache for the files being changed by tacking the `--invalidate-existing-files` argument onto your CLI command:

lmbr_aws dynamic-content upload-manifest-content --manifest-path {path_to_manifest} --deployment-name {deployment_to_use} --staging-status {staging_status} --invalidate-existing-files

A single file's cached response can also be cleared with the CLI command below:

lmbr_aws dynamic-content invalidate-file --file-path {file_name_in_s3_bucket} --caller-reference {unique_identity}

`--caller-reference` takes a value of your choosing that uniquely tags an invalidation request. Amazon CloudFront leans on it to stop you from inadvertently sending the same request twice. Submit a second invalidation request carrying the same caller reference value, and — provided the rest of the request matches too — Amazon CloudFront skips creating a fresh invalidation request.

Prerequisites: [owning command, object or section context](manifest-file.md).
