# Decoding a URL with Script Canvas: Decoding a URL with Script Canvas, Step 1: Add Nodes to Decode a URL, Step 2: Add Nodes to Display the Result

<a id="source-decoding-a-url-with-script-canvas"></a> <a id="source-decoding-a-url-with-script-canvas-1"></a> <a id="source-step-1-add-nodes-to-decode-a-url"></a> <a id="source-step-2-add-nodes-to-display-the-result-1"></a>

The **AWSBehaviorURL** **Decode** node in Script Canvas turns an encoded URL back into a plain one, like the example here:

```
http%3A%2F%2Fwww.example.com%2Fpage.html
```

Decoding swaps every escape sequence back for its ordinary character, producing output like this:

```
http://www.example.com/page.html
```

**Topics**
+ [Step 1: Add Nodes to Decode a URL](add-nodes-to-decode-a-url.md)
+ [Step 2: Add Nodes to Display the Result](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-url-decode-sc.md#cloud-canvas-cloud-gem-aws-url-decode-sc-display-result)
+ [Step 3: Test the URL Decoder](test-the-url-decoder.md)

### Step 1: Add Nodes to Decode a URL

Walk through the steps below to build a Script Canvas graph that decodes a URL.

**To create a graph that decodes a URL node**

1. From Lumberyard Editor's **Tools** menu, open **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag the **On Graph Start** node onto the canvas.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorURL**, or scroll until you reach **AWSBehaviorURL**.

1. Select **AWSBehaviorURL**. **Node Inspector** then shows **AWSBehaviorURL Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorURL** so the **URL** box appears. The **URL** field is the variable's input; enter an encoded URL there (such as `http%3A%2F%2Fwww.example.com%2Fpage.html`)

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorURL** onto the canvas, which creates the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorURL** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorURL**.

1. Place the **Decode** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Decode** node.

1. Wire the **AWSBehavioralURL** pin of **Get Variable 1** to the **AWSBehavioralURL:0** pin of the **Decode** node.

### Step 2: Add Nodes to Display the Result

Were you to save the graph and start the level right now, the **Get Variable** node would feed its value into the **Decode** node, which would decode it — yet nothing would appear on screen. Making the result visible takes adding **AWSBehaviorURLNotificationBus** nodes plus a **Print** node to the graph. Those nodes listen for `AWSBehaviorURL` events and surface the decoding results in the Lumberyard console window.

**To display the decoded URL in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorURLNotificationBus**.

1. Drag **OnError** onto the canvas, dropping it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug**, then drag **Print** to the right of the two **AWSBehaviorURLNotificationBus** nodes on the canvas. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSBehaviorURLNotificationBus OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSBehaviorURLNotificationBus OnError** and **OnSuccess** nodes to the **Value** pin of **Print**. At this point your canvas should resemble the image below:
Illustration: A Script Canvas graph that decodes a URL ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-url-decode-sc.md)).

1. Save the canvas under a name such as `MyUrlDecoder.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.
