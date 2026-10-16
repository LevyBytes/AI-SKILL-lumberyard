# Uploading a File to Amazon S3 with Script Canvas: Step 3: Test Upload a File to Amazon S3, Step 4: Verify the Upload

<a id="source-step-3-test-upload-a-file-to-amazon-s3"></a> <a id="source-step-4-verify-the-upload"></a>

With the graph built, attach it to an entity and run the script.

**To test uploading to Amazon S3**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **mys3uploadtest (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports that the operation succeeded, as in the example below.

```
   general.enter_game_mode
   Returned:
   (Found resource management based identity pool %s.) - us-east-1:guid
   (Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
   (CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
   Disable Accelerators
   (Script Canvas) - File Uploaded
   general.exit_game_mode
```

### Step 4: Verify the Upload

Confirming the file reached Amazon S3 can be done from the AWS Management Console.

**To verify that the test file has been uploaded to Amazon S3**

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

1. Within the Amazon S3 management console, open the bucket you pinpointed in step 2.

1. The `s3uploadtest.txt` file shows up in the bucket.


Prerequisites: [owning section or bus context](add-nodes-that-upload-a-file-to-amazon-s3.md).
