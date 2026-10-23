# Generating an Amazon S3 Presigned URL With Script Canvas

<a id="source-generating-an-amazon-s3-presigned-url-with-script-canvas"></a> <a id="source-generating-an-amazon-s3-presigned-url-with-script-canvas-1"></a> <a id="source-add-nodes-that-generate-a-presigned-url"></a> <a id="source-add-nodes-to-display-the-result"></a> <a id="source-test-generate-a-presigned-url"></a>

Sharing Amazon S3 objects with others is what [presigned URLs] are for. In Script Canvas, the **Presign** node produces a presigned URL pointing at an Amazon S3 object you name.

### Add Nodes that Generate a Presigned URL

**To use the **Presign** node to presign a URL**

1. Push a plain text file named `presigntest.txt` up to the `s3nodeexamples` bucket.

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag **On Graph Start** onto the canvas.

1. In **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorS3Presign**, or scroll until you reach **AWSBehaviorS3Presign**.

1. Select **AWSBehaviorS3Presign**. **Node Inspector** then shows **AWSBehaviorS3Presign Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorS3Presign** to reveal the input fields. Enter or pick the values from the following table.

   | Input field | Value |
   | --- | --- |
   | `BucketName` | `CloudGemAWSBehavior.s3nodeexamples` |
   | `KeyName` | `presigntest.txt` |
   | `RequestMethod` | `GET` |
   | `ContentType` | `text/html` |

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorS3Presign** onto the canvas, which creates the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorS3Presign** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorS3Presign**.

1. Place the **Presign** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Presign** node.

1. Wire the **AWSBehaviorS3Presign** pin of **Get Variable 1** to the **AWSBehaviorS3Presign:0** pin of the **Presign** node.

### Add Nodes to Display the Result

To observe whether the operation worked, add **AWSBehaviorS3PresignNotificationBus** nodes plus a **Print** node to the graph. They listen for `AWSBehaviorS3PresignNotificationBus` events and surface the outcome in the Lumberyard console window.

**To display the success or failure of the presign operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorS3PresignNotificationBus**.

1. Drag **OnError** onto the canvas, dropping it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug** and drag **Print** to the right of the two **AWSBehaviorS3PresignNotificationBus** nodes on the canvas. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSBehaviorS3PresignNotificationBus OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSBehaviorS3PresignNotificationBus OnError** and **OnSuccess** nodes to the **Value** pin of **Print**. At this point your canvas should resemble the image below:
Illustration: A Script Canvas graph that presigns a URL for an object in Amazon S3 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-presign-sc.md)).

1. Save the canvas under a name such as `MyS3PresignTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.

### Test Generate a Presigned URL

With the graph built, attach it to an entity and run a test.

**To test the presigned Amazon S3 URL**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **mys3presigntest (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports that the operation succeeded, as in the example below.

```
   (Script Canvas) - 
```
