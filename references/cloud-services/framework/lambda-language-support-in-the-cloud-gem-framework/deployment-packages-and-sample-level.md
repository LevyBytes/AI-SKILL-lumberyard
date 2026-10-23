# Lambda Language Support in the Cloud Gem Framework

<a id="source-notes"></a> <a id="source-examples-and-sample-level"></a> <a id="source-running-the-sample-level"></a> <a id="source-prerequisites"></a> <a id="source-additional-resources"></a>

1. Build a Lambda function deployment package for whichever runtime you are targeting by following the steps in [Creating a Deployment Package].

1. Name the packaged `.zip` or `.jar` file after the `FunctionName` property in the function's `LambdaConfiguration` section.

1. Drop the package file (`DotnetLambda.zip`, for instance) into the `lumberyard_version\dev\Gems\gem_directory\vN\AWS\lambda-code\` directory.

### Notes

Keep the following in mind whenever you build non-Python Lambda functions for Cloud Canvas:
+ For .NET Lambda functions, the Visual Studio tools won't produce a Lambda function deployment package on their own. The [.NET Core CLI] topic in the *AWS Lambda Developer Guide* walks through the steps.
+ Building a Java `.jar` package by way of the [Eclipse IDE] and [Apache Maven] yields a Maven-produced `.jar` named `project-SNAPSHOT.jar`. Both that naming scheme and a plain `project.jar` file are handled by the Cloud Canvas uploader.
+ The `Handler` property is formatted differently by each runtime. Consult the table that follows.

  | Language | `Handler` format |
  | --- | --- |
  | .NET | `Project::namespace.class::function` |
  | Java | `package.class`, where `class` implements `RequestHandle`. |
  | Go | The name of the executable that `go build` produces. |

### Examples and Sample Level

Shipped with Lumberyard, the AWS Lambda Language Demo cloud gem carries skeleton "Hello World" Lambda function samples in Python, Java, .NET, Go, and node.js. Those files live in the `lumberyard_version\dev\Gems\AWSLambdaLanguageDemo\v1\AWS\lambda-code` directory.

### Running the Sample Level

A sample level called LambdaLanguage, bundled in the CloudGemSamples project cloud gem, demonstrates Cloud Canvas support for Lambda languages.

#### Prerequisites

Before you can run the sample, the following must be in place:
+ You are on Lumberyard version 1.16 or newer.
+ The CloudGemSamples project is switched on for your Lumberyard project (in the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md), select **CloudGemSamples**).
+ By way of the [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md) or the [lmbr_aws command line tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md), you have created the following:
  + A [project stack](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-project-stack.md) for your project.
  + A [deployment](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-deployments.md) for your project that takes in the **AWSLambdaLanguageDemo** resource group.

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

Prerequisites: [owning command, object or section context](overview.md), [full section setup and conditions](overview.md).
