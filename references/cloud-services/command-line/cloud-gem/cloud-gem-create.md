# cloud-gem create: cloud-gem create

<a id="source-cloud-gem-create"></a>

Create a cloud gem. New as of Lumberyard 1.11.

On top of the [Common Arguments](../common-arguments.md), the `cloud-gem create` command takes these arguments:
+ `--directory {path}`

Optional. Where the gem gets created. Defaults to `\dev\Gems\{name}\v{N}`, where *{name}* is whatever the `--gem` option specified and *{N}* is the major part of the gem version number as set by the `--version` option.
+ `--enable`

Optional. Switch the gem on for the current project as it's created. By default a newly created gem stays off.
+ `--gem {name}`

Required. The name of the gem to create.
+ `--initial-content {initial-content-type}`

Optional. Seed the cloud gem's `AWS` directory with the contents named by `{initial-content-type}`.

The possible values for `{initial-content-type}` are below.
**Note**
Before the `api` content options will work, do one of these:
Within Lumberyard Setup Assistant, choose **Compile the game code**
From a command prompt window in the `\dev\Tools\LmbrSetup\Win` directory, run the command below:

```
     lmbr capabilities enable compilegame
```

  + `api-lambda`

Sets up a resource group with Amazon API Gateway and AWS Lambda function resources that follow the Cloud Gem Framework's Service API pattern. You're free to add more AWS resources later.
  + `api-lambda-bucket`

Sets up a resource group with API Gateway and Lambda function resources that follow the Cloud Gem Framework's Service API pattern. Also adds an Amazon S3 bucket resource.
  + `api-lambda-dynamodb`

Sets up a resource group with API Gateway and Lambda function resources that follow the Cloud Gem Framework's Service API pattern. Also adds an Amazon DynamoDB table resource.
  + `bucket`

Sets up a resource group holding an Amazon S3 bucket resource.
  + `lambda`

Sets up a resource group holding a Lambda function resource.
  + `no-resources`

Sets up a resource group holding no resources (apart from [AccessControl](../../framework/security.md), which is mandatory). This is the default.
  + `resource-manager-plugin`

Sets up a resource manager plugin.
+ `--no-cpp-code`

Optional. Sets up a gem carrying no C++ code that doesn't build into a `.dll` file. Such a gem may still hold resource group definitions and/or resource manager plugins.
+  `--version {version}`

Optional. Pin the gem version to the number given by `{version}`. Defaults to `1.0.0`. The version number has to follow the `{number}.{number}.{number}` format.


Prerequisites: [common arguments and configuration](../common-arguments.md).
