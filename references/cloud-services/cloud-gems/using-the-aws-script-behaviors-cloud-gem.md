# Using the AWS Script Behaviors Cloud Gem: Using the AWS Script Behaviors Cloud Gem, Prerequisites

<a id="source-using-the-aws-script-behaviors-cloud-gem"></a> <a id="source-using-the-aws-script-behaviors-cloud-gem-1"></a> <a id="source-prerequisites"></a>

The AWS Script Behaviors cloud gem in Amazon Lumberyard exists so your game can wire up a handful of common AWS behaviors. You drive those behaviors from either Script Canvas or Lua script. The set covers things like decoding URLs, running HTTP GET operations, moving files to and from Amazon S3, and calling AWS Lambda functions. For the programmatic side of the AWS Script Behaviors cloud gem, see [AWS Behavior Context Reflections](../framework/aws-behavior-context-reflections.md).

### Prerequisites

Before this cloud gem's features are usable, run through the following steps.

1. Turn on **Cloud Gem AWS Script Behaviors** within Project Configurator. The examples here lean on the **CloudGemSamples** project, which Project Configurator can likewise enable. By default, that project already has the AWS Script Behaviors cloud gem switched on.

1. Open Cloud Canvas Resource Manager and either refresh your deployment or upload every resource sitting in the **CloudGemAWSScriptBehaviors** resource group.

**Topics**
+ [Prerequisites](using-the-aws-script-behaviors-cloud-gem.md#source-prerequisites)
+ [Decoding a URL with Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-url-decode-sc.md)
+ [Performing HTTP GET with Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-http-get-sc.md)
+ [Uploading a File to Amazon S3 with Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-upload-sc.md)
+ [Downloading a File from Amazon S3 with Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-download-sc.md)
+ [Generating an Amazon S3 Presigned URL With Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-presign-sc.md)
+ [Invoking an AWS Lambda Function from Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc.md)
