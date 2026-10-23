# Uploading a File to Amazon S3 with Script Canvas

<a id="source-uploading-a-file-to-amazon-s3-with-script-canvas-decoding-a-url-with-script-canvas-testing-the-dynamic-content-system-cloud-gem-framework-"></a> <a id="source-overview"></a> <a id="source-uploading-a-file-to-amazon-s3-with-script-canvas"></a> <a id="source-uploading-a-file-to-amazon-s3-with-script-canvas-1"></a> <a id="source-step-1-add-nodes-that-upload-a-file-to-amazon-s3"></a> <a id="source-step-2-add-nodes-to-display-the-result"></a>

Script Canvas lets you push a file from your machine into an Amazon S3 bucket of your choosing through the **AWSBehaviorS3Upload** node. When the object you name already exists, it gets replaced.

**Topics**
+ [Step 1: Add Nodes that Upload a File to Amazon S3](add-nodes-that-upload-a-file-to-amazon-s3.md)
+ [Step 2: Add Nodes to Display the Result](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-upload-sc.md#cloud-canvas-cloud-gem-aws-s3-upload-sc-display-result)
+ [Step 3: Test Upload a File to Amazon S3](test-upload-a-file-to-amazon-s3.md)
+ [Step 4: Verify the Upload](test-upload-a-file-to-amazon-s3.md)

### Step 1: Add Nodes that Upload a File to Amazon S3

The procedure below walks you through building a Script Canvas graph that sends a file to Amazon S3. For its example it relies on the `lumberyard_version\dev\Cache\CloudGemSamples\pc\cloudgemsamples\levels\awsbehaviorexamples\testdata\s3example.txt` file that comes bundled with Lumberyard.

**To upload a file to Amazon S3**

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag **On Graph Start** onto the canvas.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorS3Upload**, or scroll until you reach **AWSBehaviorS3Upload**.

1. Select **AWSBehaviorS3Upload**. **Node Inspector** then shows **AWSBehaviorS3Upload** **Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorS3Upload** to reveal the input fields. Enter the values from the following table into their matching boxes. `KeyName` is the name the file will carry on Amazon S3.

   | Input field | Value | Description |
   | --- | --- | --- |
   | `BucketName` | `CloudGemAWSScriptBehaviors.s3nodeexamples` | The Amazon S3 bucket that receives the file. |
   | `KeyName` | `uploadtest.txt` | The file's name inside the bucket. |
   | `LocalFileName` | `levels\awsbehaviorexamples\testdata\s3example.txt` | The file to upload, given as its path from the project folder plus its name. File path aliases such as `@user@` work, and paths resolve against `@assets@` by default; see Asset IDs and File Paths. |
   | `ContentType` | `text/html` | MIME type sent with the upload; `text/html` suits this text file. |

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorS3Upload** onto the canvas, which creates the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorS3Upload** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorS3Upload**.

1. Place the **Upload** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Upload** node.

1. Wire the **AWSBehaviorS3Upload** pin of **Get Variable 1** to the **AWSBehaviorS3Upload:0** pin of the **Upload** node.

### Step 2: Add Nodes to Display the Result

To observe whether the operation worked, add **AWSBehaviorS3UploadNotificationBus** nodes plus a **Print** node to the graph. They listen for `AWSBehaviorS3UploadNotificationBus` events and surface the outcome in the Lumberyard console window.

**To display the success or failure of the upload operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorS3UploadNotificationBus**.

1. Drag **OnError** onto the canvas, dropping it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug** and drag **Print** to the right of the two **AWSBehaviorS3UploadNotificationBus** nodes on the canvas. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSBehaviorS3UploadNotificationBus OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSBehaviorS3UploadNotificationBus OnError** and **OnSuccess** nodes to the **Value** pin of **Print**. At this point your canvas should resemble the image below:
Illustration: A Script Canvas graph that uploads a file to Amazon S3 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-upload-sc.md)).

1. Save the canvas under a name such as `MyS3UploadTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.
