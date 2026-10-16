# Resource Mappings

<a id="source-resource-mappings"></a> <a id="source-resource-mappings-1"></a> <a id="source-the-mappings-component"></a> <a id="source-the-mappings-component-ebus"></a> <a id="source-using-mappings-in-aws-flow-nodes"></a> <a id="source-using-mappings-in-lambda-functions"></a>

A resource mapping is what ties the friendly names a game declares in its [Resource Definitions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md) to the real names that AWS assigns to the resources built for one or more particular [Resource Deployments](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-deployments.md). To illustrate, a DynamoDB table referred to as `LeaderboardTable` might end up mapped onto something resembling the following:

```
CloudGemSamples-CGSamplesDeployment-CloudGemLeaderboard-78AIXR0N0O4N-LeaderboardTable-1I1ZC6YO7KU7F
```

Reading that sample from left to right: `CloudGemSamples` identifies the project stack, `CGSamplesDeployment` identifies the deployment, and `CloudGemLeaderboard` identifies the resource group. AWS CloudFormation injects the `78AIXR0N0O4N` and `1I1ZC6YO7KU7F` segments so the full name stays unique across time. Because of that, deleting a resource and recreating another one under the same logical name still yields a different physical resource ID.

Teams normally rely on one deployment (and therefore one set of mappings) while building the game and a separate deployment for the shipped version. On top of that, individual development, test, and other teams frequently run their own deployments, giving each team a mapping set of its own.

Which deployment serves as the development default is recorded in the [**project-settings.json**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-deployments.md#cloud-canvas-project-settings) file. That file lives in the Amazon S3 configuration bucket at `/s3/buckets/<projectname>-configuration-<ID>/project-settings.json`. Any individual user can override it through the `dev\Cache\{project}\pc\user\AWS\` [user-settings.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. To switch the default deployment, run the `lmbr_aws` [deployment default](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-default) command or go through the [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-select-deployment.md#cloud-canvas-ui-select-deployment-default).

Whenever you launch the game from the Lumberyard IDE during development by pressing **Ctrl+G**, the mappings in play come from the [user-settings.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. Lumberyard refreshes that file on its own whenever the default deployment changes, whenever the default deployment is updated, and whenever Lumberyard Editor launches. For a manual refresh, run the `lmbr_aws` [mappings update](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command.

For a release build started by a game launcher built in Lumberyard, the player-role and server-role mappings instead reside in the `dev\{project}\Config\` directory. You refresh those by hand with the `lmbr_aws` `[`mappings update --release`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update)` command, which writes a `<deployment_name>.player.awsLogicalMappings.json` file for the player role plus a `<deployment_name>.server.awsLogicalMappings.json` file for the server role. To pick which deployment supplies the release mappings, pass the `--deployment {deployment_name}` argument to the `lmbr_aws mappings update` command.

### The Mappings Component

Starting with Lumberyard 1.11, a Mappings component inside the Cloud Gem Framework Gem carries out the mapping work. That Mappings component (`dev\Gems\CloudGemFramework\vN\Code\Source\MappingsComponent.h`) is a required system component, and it supersedes the earlier code at `\dev\Code\CryEngine\LmbrAWS\Configuration\ClientManagerImpl`. At runtime the component reads the `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json` files off disk.

### The Mappings Component EBus

An [EBus](../engine-apis/reflection-and-serialization/behavior-context/enums.md) backs the mappings component; you'll find it at `dev\Code\CryEngine\CryCommon\CloudCanvas\CloudCanvasMappingsBus.h`. Whenever the Cloud Gem Framework issues a call to a service API, it leans on this EBus to convert the service name into its ARN. The calls this EBus exposes are shown in the code below.

```
// Given the friendly name of the resource, return the ARN (physical name).
virtual AZStd::string GetLogicalToPhysicalResourceMapping(const AZStd::string& logicalResourceName) = 0;

// Set a friendly (logical) to ARN (physical) mapping for the specified resource type.
virtual void SetLogicalMapping(AZStd::string resourceType, AZStd::string logicalName, AZStd::string physicalName) = 0;

// Return all mappings that have the specified type (for example, AWS::Lambda::Function or Custom::ServiceApi).
virtual AZStd::vector<AZStd::string> GetMappingsOfType(const AZStd::string& resourceType) = 0;

// Return all mapping data.
virtual MappingData GetAllMappings() = 0;

// Load mappings from disk.
virtual bool LoadLogicalMappingsFromFile(const AZStd::string& mappingsFileName) = 0; 

// If the protected flag is set in the mapping, the following function returns true.  
// Because protected resources are likely to be live and customer facing, users should be 
// warned accordingly and given the option not to connect.
virtual bool IsProtectedMapping() = 0;

// Set the mapping to protected.
 virtual void SetProtectedMapping(bool isProtected) = 0;
```

Reaching down to this low level of mappings is rarely necessary. ScriptCanvas and FlowNodes both take friendly names and resolve them into ARNs on their own before issuing any AWS request.

### Using Mappings in AWS Flow Nodes

Mappings apply to any AWS flow node that exposes a `TableName` (DynamoDB), `FunctionName` (Lambda), `QueueName` (Amazon SQS), `TopicARN` (Amazon SNS), or `BucketName` (Amazon S3) port. Give the port a value shaped like *{resource-group}*.*{resource}*, in which *{resource-group}* is the resource group that declares the resource and *{resource}* is the resource name as listed in the *Resources* section of that group's `resource-template.json` file.

### Using Mappings in Lambda Functions

A Lambda function that belongs to a resource group frequently has to reach other resources declared by the same group. For that to work, the function's code needs some means of turning a friendly resource name into the real name used in AWS API calls. The `LambdaConfiguration` resource supplies those mappings to the Lambda code along with other settings. See [LambdaConfiguration](custom-resources/metadata-linking-a-user-pool-to-an-identity-pool.md) for further detail.
