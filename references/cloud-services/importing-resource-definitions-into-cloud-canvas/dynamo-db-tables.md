# Importing Resource Definitions into Cloud Canvas: Dynamo DB Tables, Amazon S3 Buckets, Lambda Functions, Amazon SNS Topics, SQS Queues

<a id="source-dynamo-db-tables"></a> <a id="source-amazon-s3-buckets"></a> <a id="source-lambda-functions"></a> <a id="source-amazon-sns-topics"></a> <a id="source-sqs-queues"></a>

For DynamoDB tables, Cloud Canvas imports the following resource attributes:
+ `AttributeDefinitions`
+ `GlobalSecondaryIndexes`
+ `KeySchema`
+ `LocalSecondaryIndexes`
+ `ProvisionedThroughput`
+ `StreamSpecification`

### Amazon S3 Buckets

For Amazon S3 buckets, Cloud Canvas imports the following resource attributes:
+ `CorsConfiguration`
+ `LifecycleConfiguration`
+ `NotificationConfiguration`
+ `Tags`
+ `VersioningConfiguration`
+ `WebsiteConfiguration`

For Amazon S3 buckets, Cloud Canvas also imports the following related resources:
+ Lambda functions
+ Amazon SQS queues
+ Amazon SNS topics

### Lambda Functions

For Lambda functions, Cloud Canvas imports the following resource attributes:
+ `Code`
+ `Description`
+ `Handler`
+ `MemorySize`
+ `Role`
+ `Runtime`
+ `Timeout`
+ `VpcConfig`

For Lambda functions, Cloud Canvas also imports the following related resources:
+ Lambda function configurations
+ Lambda function permissions
+ DynamoDB tables
+ Event source mappings

### Amazon SNS Topics

For Amazon SNS topics, Cloud Canvas imports the following resource attributes:
+ `DisplayName`
+ `Subscription`

For Amazon SNS topics, Cloud Canvas also imports any Lambda functions that are related resources.

### SQS Queues

For SQS queues, Cloud Canvas imports the following resource attributes:
+ `DelaySeconds`
+ `MaximumMessageSize`
+ `MessageRetentionPeriod`
+ `ReceiveMessageWaitTimeSeconds`
+ `RedrivePolicy`
+ `VisibilityTimeout`


Prerequisites: [owning command, object or section context](importing-resources-using-lumberyard-editor.md).
