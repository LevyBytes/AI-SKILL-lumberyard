# Aws Behavior Context Reflections, Lambda Language Support In The Cloud Gem Framework

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: AWS Behavior Context Reflections; Lambda Language Support in the Cloud Gem Framework.

## AWS Behavior Context Reflections

### AWS Behavior Context Reflections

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

#### AWSBehaviorAPINotificationsBus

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

#### AWSBehaviorS3UploadNotificationsBus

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

#### AWSBehaviorS3DownloadNotificationsBus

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

#### AWSBehaviorS3PresignNotificationsBus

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

#### AWSBehaviorHTTPNotificationsBus

The methods below belong to the `AWSBehaviorHTTPNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnSuccess(string resultBody) | Fires when the GET operation succeeds. The resultBody parameter holds the request response body. |
| void OnError(string errorBody) | Fires when the GET operation fails. The errorBody parameter holds the error body. |
| void GetResponse(int responseCode, StringMap headerMap, string contentType, string responseBody) | Fires once the request comes back with a response. The parameters carry the following: `responseCode` – The HTTP response code. `headerMap` – Holds all of the header information and can be handed off to a [StringMap](#cloud-canvas-cgf-aws-behavior-context-reflections-stringmap-class) `map` property. `contentType` – Holds the MIME content type of the response data. `responseBody` – Holds the response data as a string. |

### JSON Class

Walks and parses JSON data. This class reads JSON but does not write it. For writing JSON, fall back on the string utilities your chosen language provides.

A few languages offer no iterator support for JSON. To get around that, the `JSON` class keeps a current value state that it updates as it walks the tree of JSON data. Because that data breaks down into objects and arrays, this current value resolves either to whatever sits under the active object key or to whatever occupies the position you're at within the array. For examples, look at the sample code in the `\dev\CloudGemSamples\Scripts\AWSBehaviorJSONTest.lua` file.

The `JSON` class carries no properties. Its methods are listed in the table below.

**Methods**

| Method | Description |
| --- | --- |
| int EnterArray() | When the current value is an array, makes its first element the current value and returns how many elements the array holds. |
| void EnterObject(string key) | When the current value is an object, makes the value at the named key the current value. |
| void ExitArray() | When the current value was set through EnterArray, restores the current value to the array entered before that EnterArray call. |
| void ExitCurrentObject() | When the current value was set through EnterObject, restores the current value to the object entered before that EnterObject call. |
| void FromString(string JSONString) | Loads the JSON object from a JSON string. Any parsing errors get logged to the console. |
| boolean GetBoolean() | When the current value is a Boolean, returns that Boolean's value. Otherwise returns false. |
| double GetDouble() | When the current value is a double, returns that double's value. Otherwise returns 0. |
| integer GetInteger() | When the current value is an integer, returns that integer's value. Otherwise returns 0. |
| string GetString() | When the current value is a string, returns that string's value. Otherwise returns an empty string. |
| boolean IsArray() | Returns true only when the current value is an array. |
| boolean IsBoolean() | Returns true only when the current value is a Boolean. |
| boolean IsDouble() | Returns true only when the current value is a double. |
| boolean IsInteger() | Returns true only when the current value is an integer. |
| boolean IsObject() | Returns true only when the current value is an object. |
| boolean IsString() | Returns true only when the current value is a string. |
| void LogToDebugger() | Prints the whole JSON object to the console in human-readable form. |
| boolean NextArrayItem() | Advances the current value to the next array element. Returns false when the current element is the array's last one. |
| string ToString() | Returns the entire JSON object as a string. |

The JSON class carries no corresponding EBus.

### AWSBehaviorURL Class

"URL decode" functionality is what the `AWSBehaviorURL` class provides. It strips any escape characters out of the named URL and returns the result.

**Properties**

| Property | Description |
| --- | --- |
| string URL | The URL to decode. |

**Methods**

| Method | Description |
| --- | --- |
| void Decode() | Decodes the named URL. |

#### AWSBehaviorURLNotificationsBus

The methods below belong to the `AWSBehaviorURLNotificationsBus`.

**Methods**

| Method | Description |
| --- | --- |
| void OnError(string error) | Fires if the URL could not be decoded. The error parameter holds the reasons it failed. |
| void OnSuccess(string result) | Fires if the URL was decoded successfully. The result parameter holds the decoded string. |

### StringMap Class

A plain mapping of string key–value pairs. Although the `StringMap` class turns up most often alongside the HTTP `Get` class, it is handy for general string map work too.

**Properties**

| Property | Description |
| --- | --- |
| map | Holds a string map handed over by another method for parsing. |

**Methods**

| Method | Description |
| --- | --- |
| void Clear() | Empties every key–value pair out of the map. |
| int GetSize() | Returns how many key–value pairs the map currently holds. |
| string GetValue(string key) | Returns the value at the named key. When that key isn't present, returns an empty string and leaves the key out of the map. |
| boolean HasKey(string key) | Returns true when the map holds the named key. |
| void LogToDebugger() | Prints every key–value pair to the console. |
| void RemoveKey(string key) | Drops the key–value pair matching the named key from the map. When the named key isn't there, it fails quietly without an error. |
| void SetValue(string key, string value) | Sets the named key to the named value. When the key is absent, the key–value pair is added; when it already exists, its current value is replaced with the named value. |

There is no corresponding EBus handler for the `StringMap` class.

## Lambda Language Support in the Cloud Gem Framework

### Lambda Language Support in the Cloud Gem Framework

Lambda deployment packages whose functions are written in Node.js, Python 3.7 or newer, Java, Go, or the .NET framework are all supported by Lumberyard.

**To add a non-Python Lambda function to a cloud gem**

1. Insert a fresh Lambda function and Lambda configuration into the `Resources` block of your `resource_template.json` file.

The sample below gives the entries for the .NET Lambda function found in the `resource_template.json` file of the AWS Lambda Language Demo cloud gem.

```
   [ … ]
       "Resources": {
           "AccessControl": {
               "DependsOn": [
                   "PythonLambda",
                   "JavaJarLambda",
                   "DotnetLambda",
                   "GoLambda",
                   "NodeLambda"
               ],
               "Properties": {
                   "ConfigurationBucket": {
                       "Ref": "ConfigurationBucket"
                   },
                   "ConfigurationKey": {
                       "Ref": "ConfigurationKey"
                   },
                   "ServiceToken": {
                       "Ref": "ProjectResourceHandler"
                   }
               },
               "Type": "Custom::AccessControl"
           },
   [ … ]
   "DotnetLambda": {
       "Properties": {
           "Code": {
               "S3Bucket": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "ConfigurationBucket"
                   ]
               },
               "S3Key": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "ConfigurationKey"
                   ]
               }
           },
           "Handler": "DotnetLambda::DotnetLambda.Function::FunctionHandler",
           "Role": {
               "Fn::GetAtt": [
                   "DotnetLambdaConfiguration",
                   "Role"
               ]
           },
           "Environment": {
               "Variables": {
                   "Fn::GetAtt": [
                       "DotnetLambdaConfiguration",
                       "CCSettings"
                   ]
               }
           },
           "Runtime": {
               "Fn::GetAtt": [
                   "DotnetLambdaConfiguration",
                   "Runtime"
               ]
           }
       },
       "Type": "AWS::Lambda::Function"
   },
   "DotnetLambdaConfiguration": {
       "Properties": {
           "ConfigurationBucket": {
               "Ref": "ConfigurationBucket"
           },
           "ConfigurationKey": {
               "Ref": "ConfigurationKey"
           },
           "FunctionName": "DotnetLambda",
           "Runtime": "dotnetcore1.0",
           "ServiceToken": {
               "Ref": "ProjectResourceHandler"
           }
       },
       "Type": "Custom::LambdaConfiguration"
   },
   [ … ]
   ```

1. Build a Lambda function deployment package for whichever runtime you are targeting by following the steps in [Creating a Deployment Package].

1. Name the packaged `.zip` or `.jar` file after the `FunctionName` property in the function's `LambdaConfiguration` section.

1. Drop the package file (`DotnetLambda.zip`, for instance) into the `lumberyard_version\dev\Gems\gem_directory\vN\AWS\lambda-code\` directory.

### Notes

Keep the following in mind whenever you build non-Python Lambda functions for Cloud Canvas:
+ For .NET Lambda functions, the Visual Studio tools won't produce a Lambda function deployment package on their own. The [.NET Core CLI] topic in the *AWS Lambda Developer Guide* walks through the steps.
+ Building a Java `.jar` package by way of the [Eclipse IDE] and [Apache Maven] yields a Maven-produced `.jar` named `project-SNAPSHOT.jar`. Both that naming scheme and a plain `project.jar` file are handled by the Cloud Canvas uploader.
+ The `Handler` property is formatted differently by each runtime. Consult the table that follows.
****
[See the AWS documentation website for more details]

### Examples and Sample Level

Shipped with Lumberyard, the AWS Lambda Language Demo cloud gem carries skeleton "Hello World" Lambda function samples in Python, Java, .NET, Go, and node.js. Those files live in the `lumberyard_version\dev\Gems\AWSLambdaLanguageDemo\v1\AWS\lambda-code` directory.

### Running the Sample Level

A sample level called LambdaLanguage, bundled in the CloudGemSamples project cloud gem, demonstrates Cloud Canvas support for Lambda languages.

#### Prerequisites

Before you can run the sample, the following must be in place:
+ You are on Lumberyard version 1.16 or newer.
+ The CloudGemSamples project is switched on for your Lumberyard project (in the [Project Configurator](configurator-intro.md), select **CloudGemSamples**).
+ By way of the [Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md) or the [lmbr_aws command line tool](cloud-canvas-command-line.md), you have created the following:
  + A [project stack](cloud-canvas-ui-rm-project-stack.md) for your project.
  + A [deployment](cloud-canvas-ui-rm-deployments.md) for your project that takes in the **AWSLambdaLanguageDemo** resource group.

**To run the LambdaLanguage sample level**

1. In Lumberyard Editor, pick **File**, **Open**, or press **Ctrl+O**.

1. Within the **Open a Level** dialog box, unfold **Levels**.

1. Select **LambdaLanguage** and then choose **Open**.

1. Switch into gameplay mode with **Play Game** or by pressing **Ctrl+G**. Following a brief wait, a success message appears, as the image below shows.

### Additional Resources

To learn how the sample applications were assembled, consult the following topics in the [AWS Lambda Developer Guide].

****

| Sample Application | Resource Page |
| --- | --- |
| DotNetLambda | [AWS Toolkit for Visual Studio] and [.NET Core CLI] |
| GoLambda | [Creating a Deployment Package (Go)] |
| JavajarLambda | [Creating a .jar Deployment Package Using Maven and Eclipse IDE (Java)] |
| NodeLambda | [Creating a Deployment Package (Node.js)] |
