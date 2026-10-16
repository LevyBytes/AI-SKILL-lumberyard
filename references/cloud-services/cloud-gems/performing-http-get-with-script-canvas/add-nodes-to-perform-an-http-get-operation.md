# Performing HTTP GET with Script Canvas

<a id="source-performing-http-get-with-script-canvas-invoking-an-aws-lambda-function-from-script-canvas-downloading-a-file-from-amazon-s3-with-script-canvas-generating-an-amazon-s3-presigned-url-with-script-canvas"></a> <a id="source-overview"></a> <a id="source-performing-http-get-with-script-canvas"></a> <a id="source-performing-http-get-with-script-canvas-1"></a> <a id="source-step-1-add-nodes-to-perform-an-http-get-operation"></a> <a id="source-step-2-add-nodes-to-display-the-response"></a>

Script Canvas lets you run an HTTP GET against a URL of your choosing through the **AWSBehaviorHTTP Get** node.

**Topics**
+ [Step 1: Add Nodes to Perform an HTTP GET Operation](add-nodes-to-perform-an-http-get-operation.md)
+ [Step 2: Add Nodes to Display the Response](add-nodes-to-perform-an-http-get-operation.md)
+ [Step 3: Add Nodes to Display the Success or Failure of the Operation](add-nodes-to-display-the-success-or-failure-of-the-operation.md)
+ [Step 4: Perform a Test GET](perform-a-test-get.md)

### Step 1: Add Nodes to Perform an HTTP GET Operation

Walk through the steps below to build a Script Canvas graph that runs an HTTP GET.

**To create a graph that performs an HTTP GET operation**

1. From Lumberyard Editor's **Tools** menu, open **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag the **On Graph Start** node onto the canvas.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorHTTP**, or scroll until you reach **AWSBehaviorHTTP**.

1. Select **AWSBehaviorHTTP**. **Node Inspector** then shows **AWSBehaviorHTTP Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorHTTP** so that the **URL** box is revealed.

1. The **URL** field is the variable's input; supply a URL for the GET there (such as `.

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorHTTP** onto the canvas, which produces the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorHTTP** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorHTTP**.

1. Place the **Get** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Get** node.

1. Wire the **AWSBehaviorHTTP** pin of **Get Variable 1** to the **AWSBehaviorHTTP:0** pin of the **Get** node.

### Step 2: Add Nodes to Display the Response

Surfacing the HTTP reply takes an **AWSBehaviorHTTPNotificationsBus GetResponse** node, a **ToJSON** node, and a set of **Print** nodes added to the graph. Together they report the outcome in the Lumberyard console window.

**To show the response to the HTTP request in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorHTTPNotificationsBus**.

1. Drag **GetResponse** onto the canvas, dropping it beneath the three already-connected nodes.

1. In the **Node Palette**, open **Utilities**, **String Map**, then drag **ToJSON** to a spot right of the **GetResponse** node.

1. Wire the **Out** pin of **GetResponse** to the **In** pin of **ToJSON**.

1. Wire the **StringMap** pin of **GetResponse** to the **StringMap: 0** pin of **ToJSON**.

1. In the **Node Palette**, open **Utilities**, **Debug**, then drag four **Print** nodes to the right of **ToJSON** and stack them in a column. Each **Print** node writes messages into the Lumberyard Editor console; once wired, each one will surface a separate piece of the GET response there.

1. Wire the **Out** pin of **ToJSON** to the **In** pin of the first **Print** node.

1. Wire the **Result: String** pin of **ToJSON** to the **Value** pin of the first **Print** node.

1. Wire the **Out** pin of **GetResponse** to the **In** pin of the three remaining **Print** nodes.

1. Wire the **Number** pin of **GetResponse** to the **Value** pin of the second **Print** node.

1. Wire the first **String** pin of **GetResponse** to the **Value** pin of the third **Print** node.

1. Wire the second **String** pin of **GetResponse** to the **Value** pin of the fourth **Print** node.
