# Downloading a File from Amazon S3 with Script Canvas

<a id="source-downloading-a-file-from-amazon-s3-with-script-canvas"></a> <a id="source-downloading-a-file-from-amazon-s3-with-script-canvas-1"></a> <a id="source-step-1-prepare-a-test-file-for-download"></a> <a id="source-step-2-add-nodes-to-download-a-file-from-amazon-s3"></a>

Script Canvas lets you pull a file out of an Amazon S3 bucket through the **AWSBehaviorS3Download** node.

**Topics**
+ [Step 1: Prepare a Test File for Download](prepare-a-test-file-for-download.md)
+ [Step 2: Add Nodes to Download a File from Amazon S3](prepare-a-test-file-for-download.md)
+ [Step 3: Add Nodes to Display the Result](add-nodes-to-display-the-result.md)
+ [Step 4: Test Download the File from Amazon S3](add-nodes-to-display-the-result.md)

### Step 1: Prepare a Test File for Download

The procedure below has you push a file up to Amazon S3 so that a Script Canvas script can later pull it back down.

**To prepare a test file for download from Amazon S3**

1. Using a text editor, make a plain text file and save it under the name `downloadtest.txt`.

1. Using a text editor, open the `lumberyard_version\dev\Cache\CloudGemSamples\pc\user\AWS\user-settings.json` file.

1. Within `user-settings.json`, find the Amazon S3 name belonging to the `CloudGemAWSScriptBehaviors.s3nodeexamples` bucket. That bucket name sits in the `PhysicalResourceId` attribute's string, as shown here:

```
{
   "CloudGemAWSScriptBehaviors.s3nodeexamples": {
       "PhysicalResourceId": "cgsamples14-221-cgsamples14-221dep-s3nodeexamples-16ud5gt53zjx7", 
       "ResourceType": "AWS::S3::Bucket"
  }
}
```


1. From Lumberyard Editor, choose **AWS**, **Open AWS Console**, **S3**.

1. Within the Amazon S3 management console, open the bucket you pinpointed in step 3.

1. Click **Upload** to send `downloadtest.txt` into the bucket that maps to `CloudGemAWSScriptBehaviors.s3nodeexamples`.

### Step 2: Add Nodes to Download a File from Amazon S3

With that done, build a Script Canvas script that fetches the file.

**To create a Script Canvas script to download a file from Amazon S3**

1. From Lumberyard Editor, click **Tools**, **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag **On Graph Start** onto the canvas.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorS3Download**, or scroll until you reach **AWSBehaviorS3Download**.

1. Select **AWSBehaviorS3Download**. **Node Inspector** then shows **AWSBehaviorS3Download** **Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorS3Download** to reveal the input fields. Enter the values from the following table into their matching boxes.

   | Input field | Value |
   | --- | --- |
   | `BucketName` | `CloudGemAWSBehavior.s3nodeexamples` |
   | `KeyName` | `downloadtest.txt` |
   | `LocalFileName` | `s3downloadtest.txt` |
   | `ContentType` | `text/html` |

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorS3Download** onto the canvas, which creates the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorS3Download** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorS3Download**.

1. Place the **Download** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Download** node.

1. Wire the **AWSBehaviorS3Download** pin of **Get Variable 1** to the **AWSBehaviorS3Download:0** pin of the **Download** node.
