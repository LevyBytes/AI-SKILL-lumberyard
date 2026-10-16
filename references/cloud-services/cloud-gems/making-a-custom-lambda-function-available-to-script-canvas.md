# Making a Custom Lambda Function Available to Script Canvas

<a id="source-making-a-custom-lambda-function-available-to-script-canvas"></a> <a id="source-making-a-custom-lambda-function-available-to-script-canvas-1"></a> <a id="source-adding-a-lambda-function-resource"></a> <a id="source-uploading-your-custom-lambda-function-to-aws"></a>

Follow the steps below to expose a custom Lambda function to Script Canvas:

1. Through the Project Configurator, enable **Cloud Gem AWS Script Behaviors** for your project. For guidance on adding gems to a game project, see [Enabling Gems](../../gems/enabling-gems.md).

1. From Lumberyard Editor, use the Cloud Canvas Resource Manager to register a Lambda resource under the **CloudGemAWSScriptBehaviors** resource group. Carrying out this step has Lumberyard generate a directory bearing your function's name along with a stub `main.py` code file. That directory and file take this form:

```
   lumberyard_version\dev\Gems\CloudGemAWSScriptBehaviors\AWS\lambda-code\your_function_name\main.py
```

1. Put your function code into the `main.py` file.

1. Through the Cloud Canvas Resource Manager, push the resources up to AWS. Once that finishes, Script Canvas can see your Lambda function.

What this topic walks you through is the second and fourth of those steps: using the Cloud Canvas Resource Manager both to register a custom Lambda function under the **CloudGemAWSScriptBehaviors** resource group and to upload that function to AWS.

**Topics**
+ [Adding a Lambda Function Resource](making-a-custom-lambda-function-available-to-script-canvas.md)
+ [Uploading Your Custom Lambda Function to AWS](making-a-custom-lambda-function-available-to-script-canvas.md)

### Adding a Lambda Function Resource

Lumberyard Editor lets you register a Lambda function resource under the **CloudGemAWSScriptBehaviors** resource group.

**To add a custom Lambda function to the CloudGemAWSScriptBehaviors resource group**

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Resource Manager**.

1. Beneath **Resource Groups**, pick **CloudGemAWSScriptBehaviors**.
Illustration: Select CloudGemAWSScriptBehaviors in Cloud Canvas Resource Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

1. Click **Add resource**, then pick **Lambda function**.
Illustration: Click Add resource, and then choose Lambda function in Cloud Canvas Resource Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

1. Within the **Add a Lambda function** dialog box, fill in these values.
   + **Name** – The Lambda function's name.
   + **Handler** – Points at the function's code source in the form `python_filename`.`function_name`. To reuse the `main.py` file Lumberyard generated for you, enter `main.function_name`. As an example, a function named `MyCustomAWSLambdaFunction` would take `main.MyCustomAWSLambdaFunction`.

For deeper detail on Lambda function handlers, consult [Lambda Function Handler (Python)] in the *AWS Lambda Developer Guide*.
   + **Player invokable** – Pick **Yes**. Choosing this grants the player permission to call the Lambda function.
Illustration: Add a Lambda function in the Cloud Canvas Resource Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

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
Illustration: Click Upload resources in the Cloud Canvas Resource Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

Cloud Canvas Resource Manager lets you know once the Lambda resources exist in AWS.
Illustration: Cloud Canvas Resource Manager shows that the Lambda function has been uploaded. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

From now on, whenever you use **Node Inspector** to drop an **AWSLambda Variable** node into a Script Canvas graph, your Lambda function shows up in the **functionName** box.
Illustration: Custom Lambda function available in the functionName box in the Script Canvas editor ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)).

For more, see [Invoking an AWS Lambda Function from Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc.md).
