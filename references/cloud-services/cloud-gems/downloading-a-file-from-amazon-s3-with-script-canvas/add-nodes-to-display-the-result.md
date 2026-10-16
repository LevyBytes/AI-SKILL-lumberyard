# Downloading a File from Amazon S3 with Script Canvas: Step 3: Add Nodes to Display the Result, Step 4: Test Download the File from Amazon S3

<a id="source-step-3-add-nodes-to-display-the-result"></a> <a id="source-step-4-test-download-the-file-from-amazon-s3"></a>

To observe whether the operation worked, add **AWSBehaviorS3DownloadNotificationBus** nodes plus a **Print** node to the graph. They listen for `AWSBehaviorS3DownloadNotificationBus` events and surface the outcome in the Lumberyard console window.

**To display the success or failure of the download operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorS3DownloadNotificationBus**.

1. Drag **OnError** onto the canvas and set it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug** and drag **Print** to the right of the two **AWSBehaviorS3DownloadNotificationBus** nodes on the canvas. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSBehaviorS3DownloadNotificationBus** **OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSBehaviorS3DownloadNotificationBus** **OnError** and **OnSuccess** nodes to the **Value** pin of **Print**. At this point your canvas should resemble the image below:
Illustration: A Script Canvas graph that downloads a file from Amazon S3 ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-aws-s3-download-sc.md)).

1. Save the canvas under a name such as `MyS3DownloadTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the **Script Canvas** editor.

### Step 4: Test Download the File from Amazon S3

With the graph built, attach it to an entity and run a test.

**To test downloading a file from Amazon S3**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](../../../scripting/script-canvas/script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built - for instance, **mys3downloadtest (Script Canvas)** - and then click **OK**.

1. Should the Lumberyard console window not yet be open, press ~ or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports success like this.

```
   (Script Canvas) - File Downloaded
```


The `s3downloadtest` file gets downloaded into the `lumberyard_version\dev` directory.


Prerequisites: [owning section or bus context](prepare-a-test-file-for-download.md).
