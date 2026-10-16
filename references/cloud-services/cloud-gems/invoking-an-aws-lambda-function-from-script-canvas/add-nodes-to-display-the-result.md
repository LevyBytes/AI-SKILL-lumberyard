# Invoking an AWS Lambda Function from Script Canvas: Step 2: Add Nodes to Display the Result, Step 3: Test the Lambda Function

<a id="source-step-2-add-nodes-to-display-the-result"></a> <a id="source-step-3-test-the-lambda-function"></a>

To observe whether the call worked, add **AWSLambdaHandler** nodes plus a **Print** node to the graph. They listen for `AWSLambdaHandler` events and surface the outcome in the Lumberyard console window.

**To display the output of the Lambda function in the console window**

1. Within the **Node Palette**, open **AWS, AWSLambdaHandler**.

1. Drag **OnError** onto the graph, dropping it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the graph and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug** and drag **Print** to the right of the two **AWSLambdaHandler** nodes on the graph. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSLambdaHandler** **OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSLambdaHandler** **OnError** and **OnSuccess** nodes to the **Value** pin of **Print**.
**Example**

The graph you end up with should resemble the image below.
Illustration: Example Script Canvas graph that invokes a Lambda function ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-lambda-sc.md)).

1. Save the file under a name such as `MyLambdaFunctionTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the **Script Canvas** editor.

### Step 3: Test the Lambda Function

With the graph built, attach it to an entity and run the script.

**To test the Lambda function**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within the **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the file you built — for instance, **mylambdafunctiontest (Script Canvas)** — and then click **OK**.

1. Open the Lumberyard console window by pressing **`** or by picking **Tools**, **Console**. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console prints the "Hello World" result, as in the example below.

```
   general.enter_game_mode
   Returned:
   (Found resource management based identity pool %s.) - us-east-1:guid
   (Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
   (CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
   Disable Accelerators
   (Script Canvas) - "Hello World"
```



Prerequisites: [owning section or bus context](prerequisites.md).
