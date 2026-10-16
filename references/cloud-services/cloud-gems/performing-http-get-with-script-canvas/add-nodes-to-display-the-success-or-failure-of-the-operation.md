# Performing HTTP GET with Script Canvas: Step 3: Add Nodes to Display the Success or Failure of the Operation

<a id="source-step-3-add-nodes-to-display-the-success-or-failure-of-the-operation"></a>

The next nodes you add report whether the GET succeeded or failed.

**To display the success or failure of the GET operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorHTTPNotificationsBus**.

1. Drag **OnError** onto the canvas, dropping it beneath the rest of the connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Out of **Node Palette**, **Utilities**, **Debug**, drag a **Print** node to a spot right of the **OnError** and **OnSuccess** nodes.

1. Wire the **Out** pins of both **OnError** and **OnSuccess** to the **In** pin of the new **Print** node.

1. Wire the **String** pins of both **OnError** and **OnSuccess** to the **Value** pin of the new **Print** node. At this point your canvas should resemble the image below:
Illustration: A Script Canvas graph that performs an HTTP GET operation ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-http-get-sc.md)).

1. Save the canvas under a name such as `MyHttpGetTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.


Prerequisites: [owning section or bus context](add-nodes-to-perform-an-http-get-operation.md).
