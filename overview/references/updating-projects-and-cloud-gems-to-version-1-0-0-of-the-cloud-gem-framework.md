# Updating Projects And Cloud Gems To Version 1 0 0 Of The Cloud Gem Framework, Making A Custom Lambda Function Available To Script Canvas, Using The Aws Script Behaviors Cloud Gem, Compute Farm Cloud Gem

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Updating Projects and Cloud Gems to Version 1\.0\.0 of the Cloud Gem Framework; Making a Custom Lambda Function Available to Script Canvas; Using the AWS Script Behaviors Cloud Gem; Compute Farm Cloud Gem.

## Updating Projects and Cloud Gems to Version 1\.0\.0 of the Cloud Gem Framework

### Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework

Any gem built on top of the [Cloud Gem Framework](cloud-canvas-cloud-gem-framework-intro.md) counts as a cloud gem. From Lumberyard 1.10 onward (which shipped Cloud Gem Framework 1.0.0), the new [gem versioning support](cloud-canvas-cgf-rm-versioning.md) takes most of the friction out of bringing Lumberyard cloud gem projects up to date. Projects and gems that predate Cloud Gem Framework 1.0.0, though, still have to be migrated by hand.

### Updating Existing Cloud Gem Projects

Bringing an older cloud gem project current means editing two things: the project's `gems.json` file and its runtime configuration.

**To update an existing Lumberyard project**

1. Open the project's `dev\<project-name>\gems.json` file and locate the `CloudGemFramework` entry. Set its `Version` to `1.0.0` and its `Path` to `Gems/CloudGemFramework/v1`, matching the snippet below.

```
           {
               "Path": "Gems/CloudGemFramework/v1",
               "Uuid": "6fc787a982184217a5a553ca24676cfa",
               "Version": "1.0.0",
               "_comment": "CloudGemFramework"
           },
   ```

1. Open a command prompt window and refresh the project's runtime configuration by running the command below.

```
   dev\Tools\LmbrSetup\Win\lmbr.exe projects populate-appdescriptors -projects <project-name>
   ```

To read more on `populate-appdescriptors`, consult [Projects Commands](lmbr-exe-project.md) within the [Managing Game Projects with Lmbr.exe](lmbr-exe.md) reference.

### Update the Project's AWS Directory

Refreshing the project's AWS directory requires removing the project, deployment access, and deployment template files. First, though, preserve any roles or resources you added before those template files go away.

**To update the AWS directory**

1. Remove the `<project>\AWS\project-code` directory. Should you have modified this code, carry those edits forward by updating the contents of the `CloudGemFramework\vN\lambda-code` directory.

1. Had you added roles or other resources to `<project>\AWS\project-template.json`, make a `<project>\AWS\project-template-extensions.json` file and move those resource definitions across into `project-template-extensions.json`.

1. Remove the `<project>\AWS\project-template.json` file.

1. Had you added roles or other resources to `<project>\AWS\deployment-access-template.json`, make a `<project>\AWS\deployment-access-template-extensions.json` file and move those resource definitions into `deployment-access-template-extensions.json`.

1. Remove the `<project>\AWS\deployment-access-template.json` file.

1. Had you added resources to `<project>\AWS\deployment-template.json`, make a `<project>\AWS\deployment-template-extensions.json` file and move those resource definitions into `deployment-template-extensions.json`.

1. Remove the `<project>\AWS\deployment-template.json` file.

### Update the Project's Resource Group Directories

For any resource group that has no Lambda resources, its Lambda code directories can simply be deleted.

**To remove Lambda code directories from a project resource group**

1. Across every `<project>\AWS\resource-group\<resource-group-name>` directory, inspect whether its `resource-template.json` file declares AWS Lambda function resources.

1. When the `resource-template.json` file declares no Lambda resources, remove these directories:
   + `<project>\AWS\resource-group\<resource-group-name>\lambda-function-code`
   + `<project>\AWS\resource-group\<resource-group-name>\<lambda-name>-lambda-code `

1. When the `resource-template.json` file does declare AWS Lambda function resources, carry out the steps in [Updating Lambda Code](#cloud-canvas-cgf-updating-projects-gems-updating-lambda-code).

### Updating Existing Cloud Gems

Bringing an older cloud gem current means editing its `gem.json` file and then either deleting its Lambda code directories or migrating its Lambda code.

**To update an existing cloud gem**

1. Within the `<gem>\gem.json` file, locate the `CloudGemFramework` entry and set `VersionConstraints` to the value below.

```
   "VersionConstraints": [ "~>1.0" ],
   ```

1. When `<gem>\AWS\resource-template.json` is absent or declares no AWS Lambda function resources, remove the `<gem>\AWS\lambda-function-code` directory along with any `<gem>\AWS\<lambda-name>-lambda-code` directories. Otherwise, work through the steps in [Updating Lambda Code](#cloud-canvas-cgf-updating-projects-gems-updating-lambda-code).

### Updating Lambda Code

Migrating Lambda code means rearranging your current Lambda code directories and adding `.import` files where they're called for. The reasoning behind this directory reshuffle is covered in [ Cloud Gem Framework and Resource Manager Versioning](cloud-canvas-cgf-rm-versioning.md).

**To update your Lambda code**

1. Work through the steps below for each of these Lambda code directories.
   + `<project>\AWS\resource-group\<resource-group-name>\lambda-function-code`
   + `<project>\AWS\resource-group\<resource-group-name>\<lambda-name>-lambda-code`
   + `<gem>\AWS\lambda-function-code`
   + `<gem>\AWS\<lambda-name>-lambda-code`

1. Should the code directory hold the `service.py` and `errors.py` files that back service API dispatching, remove them and drop an `.import` file carrying the line below into the directory:

```
   CloudGemFramework.LambdaService
   ```

1. Should the code directory hold a `CloudCanvas` subdirectory, remove it. If step 2 didn't require you to create an `.import` file, add one now containing the line below:

```
   CloudGemFramework.LambdaSettings
   ```

If step 2 already had you create an `.import` file, append `CloudGemFramework.LambdaSettings` to it, as shown here:

```
   CloudGemFramework.LambdaService
   CloudGemFramework.LambdaSettings
   ```

1. Relocate everything in the code directory (the new `.import` file included, if there is one) into a `<parent-dir>\lambda-code\<lambda-name>` directory. Keep these points in mind:
   + When a single `lambda-function-code` directory held code for several Lambda functions, choose which modules belong in the subdirectory under `lambda-code` and put them there.
   + When some code is shared across multiple Lambda functions, place it in a `<parent-dir>\common-code\<import-name>` directory. Use an `.import` file so that code rides along with the rest of the Lambda code at upload time.

Further detail on these changes lives in [ Cloud Gem Framework and Resource Manager Versioning](cloud-canvas-cgf-rm-versioning.md).

## Making a Custom Lambda Function Available to Script Canvas

### Making a Custom Lambda Function Available to Script Canvas

Follow the steps below to expose a custom Lambda function to Script Canvas:

1. Through the Project Configurator, enable **Cloud Gem AWS Script Behaviors** for your project. For guidance on adding gems to a game project, see [Enabling Gems](gems-system-using-project-configurator.md).

1. From Lumberyard Editor, use the Cloud Canvas Resource Manager to register a Lambda resource under the **CloudGemAWSScriptBehaviors** resource group. Carrying out this step has Lumberyard generate a directory bearing your function's name along with a stub `main.py` code file. That directory and file take this form:

```
   lumberyard_version\dev\Gems\CloudGemAWSScriptBehaviors\AWS\lambda-code\your_function_name\main.py
   ```

1. Put your function code into the `main.py` file.

1. Through the Cloud Canvas Resource Manager, push the resources up to AWS. Once that finishes, Script Canvas can see your Lambda function.

What this topic walks you through is the second and fourth of those steps: using the Cloud Canvas Resource Manager both to register a custom Lambda function under the **CloudGemAWSScriptBehaviors** resource group and to upload that function to AWS.

**Topics**
+ [Adding a Lambda Function Resource](#cloud-canvas-cloud-gem-aws-lambda-sc-adding-to-resource-group)
+ [Uploading Your Custom Lambda Function to AWS](#cloud-canvas-cloud-gem-aws-lambda-sc-adding-uploading)

### Adding a Lambda Function Resource

Lumberyard Editor lets you register a Lambda function resource under the **CloudGemAWSScriptBehaviors** resource group.

**To add a custom Lambda function to the CloudGemAWSScriptBehaviors resource group**

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Beneath **Resource Groups**, pick **CloudGemAWSScriptBehaviors**.
![[Select CloudGemAWSScriptBehaviors in Cloud Canvas Resource Manager.]]

1. Click **Add resource**, then pick **Lambda function**.
![[Click Add resource, and then choose Lambda function in Cloud Canvas Resource Manager.]]

1. Within the **Add a Lambda function** dialog box, fill in these values.
   + **Name** – The Lambda function's name.
   + **Handler** – Points at the function's code source in the form `python_filename`.`function_name`. To reuse the `main.py` file Lumberyard generated for you, enter `main.function_name`. As an example, a function named `MyCustomAWSLambdaFunction` would take `main.MyCustomAWSLambdaFunction`.

For deeper detail on Lambda function handlers, consult [Lambda Function Handler (Python)] in the *AWS Lambda Developer Guide*.
   + **Player invokable** – Pick **Yes**. Choosing this grants the player permission to call the Lambda function.
![[Add a Lambda function in the Cloud Canvas Resource Manager.]]

These properties get written into the `resource-template.json` file under the `lumberyard_version\dev\Gems\CloudGemAWSScriptBehaviors\AWS` directory.

1. Click **OK**. You can now add code to the `main.py` file Lumberyard generated for you at this location:

```
   lumberyard_version\dev\Gems\CloudGemAWSScriptBehaviors\AWS\lambda-code\your_function_name\main.py
   ```

### Uploading Your Custom Lambda Function to AWS

With your Lambda function code in place inside `main.py`, you're set to upload it to AWS so Script Canvas can reach it.

**To upload your Lambda function code to AWS**

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Beneath **Resource Groups**, pick **CloudGemAWSScriptBehaviors**.

1. Within Cloud Canvas Resource Manager, click **Upload resources** to send your Lambda function to AWS.

1. In the **Upload group resources** dialog box, click **Yes** to accept any security changes, provided you agree with them.
![[Click Upload resources in the Cloud Canvas Resource Manager.]]

Cloud Canvas Resource Manager lets you know once the Lambda resources exist in AWS.
![[Cloud Canvas Resource Manager shows that the Lambda function has been uploaded.]]

From now on, whenever you use **Node Inspector** to drop an **AWSLambda Variable** node into a Script Canvas graph, your Lambda function shows up in the **functionName** box.
![[Custom Lambda function available in the functionName box in the Script Canvas editor]]

For more, see [Invoking an AWS Lambda Function from Script Canvas](cloud-canvas-cloud-gem-aws-lambda-sc.md).

## Using the AWS Script Behaviors Cloud Gem

### Using the AWS Script Behaviors Cloud Gem

The AWS Script Behaviors cloud gem in Amazon Lumberyard exists so your game can wire up a handful of common AWS behaviors. You drive those behaviors from either Script Canvas or Lua script. The set covers things like decoding URLs, running HTTP GET operations, moving files to and from Amazon S3, and calling AWS Lambda functions. For the programmatic side of the AWS Script Behaviors cloud gem, see [AWS Behavior Context Reflections](cloud-canvas-cgf-aws-behavior-context-reflections.md).

### Prerequisites

Before this cloud gem's features are usable, run through the following steps.

1. Turn on **Cloud Gem AWS Script Behaviors** within Project Configurator. The examples here lean on the **CloudGemSamples** project, which Project Configurator can likewise enable. By default, that project already has the AWS Script Behaviors cloud gem switched on.

1. Open Cloud Canvas Resource Manager and either refresh your deployment or upload every resource sitting in the **CloudGemAWSScriptBehaviors** resource group.

**Topics**
+ [Prerequisites](#cloud-canvas-cloud-gem-aws-script-behavior-intro-prerequisites)
+ [Decoding a URL with Script Canvas](cloud-canvas-cloud-gem-aws-url-decode-sc.md)
+ [Performing HTTP GET with Script Canvas](cloud-canvas-cloud-gem-aws-http-get-sc.md)
+ [Uploading a File to Amazon S3 with Script Canvas](cloud-canvas-cloud-gem-aws-s3-upload-sc.md)
+ [Downloading a File from Amazon S3 with Script Canvas](cloud-canvas-cloud-gem-aws-s3-download-sc.md)
+ [Generating an Amazon S3 Presigned URL With Script Canvas](cloud-canvas-cloud-gem-aws-s3-presign-sc.md)
+ [Invoking an AWS Lambda Function from Script Canvas](cloud-canvas-cloud-gem-aws-lambda-sc.md)

## Compute Farm Cloud Gem

### Compute Farm Cloud Gem

****

| --- |
|  Support for this cloud Gem has ended and it is deprecated. Part of it stopped working once Lumberyard 1.28 dropped the Cloud Gem Portal it relied on. For documentation covering this Gem in earlier Lumberyard releases, look in the [Documentation Archive].  |

For divide-and-conquer jobs at scale, the Compute Farm cloud gem spreads the work across a fleet of Amazon EC2 instances. It shines on demanding, compute-bound Windows jobs such as nav mesh generation, static lightmap baking, and terrain generation. Broadly, it targets workloads that parallelize well through recursive subdivision.

Three pieces make up the Compute Farm cloud gem:

1. **Harness** – The gem's controller, which coordinates the job. It's a Python script running on every Amazon EC2 instance, looping endlessly to poll the [Amazon Simple Workflow Service (SWF)] for pending decisions and activities to execute. You're free to tailor the harness to your own needs.

1. **[Amazon Machine Image (AMI)]** – A snapshot of the machine that does the work. The AMI has to come loaded with every piece of software the job needs plus a copy of the harness. A script for building the AMI ships with the Compute Farm cloud gem.

1. **Launch Configuration and Auto Scaling Group** – Once the AMI exists, set up an [Amazon EC2 Launch Configuration] and an [Amazon EC2 Auto Scaling Group] to govern the fleet of Amazon EC2 instances that runs the AMI. The instance count you want is set on the Auto Scaling Group.

### Workflow Summary

Driven by events it pulls from [Amazon SWF], the harness runs work in three categories: **divide**, **build**, and **merge**.

You extend the harness with Python scripts that carry out these three jobs for whatever you're targeting. In the dictionary-sorting sample bundled with the cloud gem, the three jobs play out like this:
+ **Divide** a dictionary of words into several pieces.
+ **Build** a sorted slice of the dictionary out of one subset.
+ **Merge** two already-sorted subsets back together into a single sorted one.

For a top-level walkthrough and demo of the Compute Farm cloud gem applied to large-scale terrain generation, watch the [2018 GDC classroom session] on YouTube. If that specific implementation interests you, get in touch at lumberyard-feedback@amazon.com

### Account Limits

How far you can push the Compute Farm cloud gem depends on the limits set on your AWS account. These are the ones you're most apt to bump into:
+ Caps on how many on-demand Amazon EC2 instances of a given type you may run at once. For details, see [Q: How many instances can I run in Amazon EC2?]
+ Caps on your EBS volume storage. For details, see [Amazon Elastic Block Store (Amazon EBS) Limits] in the *Amazon Web Services General Reference*.
+ With many instances active, throttling caps on Amazon SWF. For details, see [Amazon SWF Limits] in the *Amazon Simple Workflow Service Developer Guide*.

If you need any of these raised, head to the [AWS Support Center].
