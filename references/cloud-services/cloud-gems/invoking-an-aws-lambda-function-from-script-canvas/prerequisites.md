# Invoking an AWS Lambda Function from Script Canvas

<a id="source-invoking-an-aws-lambda-function-from-script-canvas"></a> <a id="source-invoking-an-aws-lambda-function-from-script-canvas-1"></a> <a id="source-prerequisites"></a> <a id="source-step-1-add-nodes-to-invoke-an-aws-lambda-function"></a>

To call an AWS Lambda function, reach for the **InvokeAWSLambda** node.

**Note**
The example Lambda function used throughout this tutorial ships with Lumberyard. If you'd rather supply your own Lambda function, see [Making a Custom Lambda Function Available to Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md).

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Step 1: Add Nodes to Invoke an AWS Lambda Function](prerequisites.md)
+ [Step 2: Add Nodes to Display the Result](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc.md#cloud-canvas-cloud-gem-aws-lambda-sc-step-2-display-the-result)
+ [Making a Custom Lambda Function Available to Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)

### Prerequisites

Before the procedures in this tutorial will work, run through the following steps.

1. Within the Project Configurator, pick the **CloudGemSamples** project.

1. Push the project's resources up using either Cloud Canvas Resource Manager or the `lmbr_aws` command. Doing so produces a project stack plus a deployment in AWS.

Once those steps are done, an entry for `CloudGemAWSScriptBehaviors.AWSBehaviorLambdaExample` like the one below should appear in your `lumberyard_version\dev\CloudGemSamples\Config\deployment_name.player.awsLogicalMappings.json` file:

```
"CloudGemAWSScriptBehaviors.AWSBehaviorLambdaExample": {
    "PhysicalResourceId": "CloudGemSamples-cgsamples-AWSBehaviorLambdaExample-T4FO5C8V5RQB", 
    "ResourceType": "AWS::Lambda::Function"
},
```


### Step 1: Add Nodes to Invoke an AWS Lambda Function

The procedure below walks you through building a Script Canvas graph that calls an AWS Lambda function.

**To create a graph that invokes an AWS Lambda function**

1. From Lumberyard Editor's **Tools** menu, open **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag the **On Graph Start** node onto the graph.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSLambda**, or scroll until you reach **AWSLambda**.

1. Select **AWSLambda**. **Node Inspector** then shows **AWSLambda Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSLambda** to reveal the **functionName** and **requestBody** boxes.

1. For **functionName**, pick a Lambda function that the Cloud Canvas Resource Manager currently maps. The function used by this tutorial is **CloudGemAWSScriptBehaviors.AWSBehaviorLambdaExample**. That example Lambda function lives in the `lumberyard_version\dev\Gems\CloudGemAWSScriptBehaviors\AWS\lambda-code\AWSBehaviorLambdaExample\main.py` file, and all it does is hand back a "Hello World" string.

1. With `AWSBehaviorLambdaExample`, leave **requestBody** empty. The **requestBody** field holds a JSON string for any data you want passed along to the Lambda function.

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSLambda** onto the graph, which creates the **Get Variable 1** node. (Alternatively, drag **AWSLambda** to the graph and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSLambda**.

1. Place the **InvokeAWSLambda** node on the graph to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of **InvokeAWSLambda**.

1. Wire the **AWSLambda** pin of **Get Variable 1** to the **AWSLambda:0** pin of **InvokeAWSLambda**.
