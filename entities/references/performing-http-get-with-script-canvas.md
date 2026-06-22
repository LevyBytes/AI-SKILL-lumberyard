# Performing Http Get With Script Canvas, Invoking An Aws Lambda Function From Script Canvas, Downloading A File From Amazon S3 With Script Canvas, Generating An Amazon S3 Presigned Url With Script Canvas

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Performing HTTP GET with Script Canvas; Invoking an AWS Lambda Function from Script Canvas; Downloading a File from Amazon S3 with Script Canvas; Generating an Amazon S3 Presigned URL With Script Canvas.

## Performing HTTP GET with Script Canvas

### Performing HTTP GET with Script Canvas

Script Canvas lets you run an HTTP GET against a URL of your choosing through the **AWSBehaviorHTTP Get** node.

**Topics**
+ [Step 1: Add Nodes to Perform an HTTP GET Operation](#cloud-canvas-cloud-gem-aws-http-get-sc-add-nodes)
+ [Step 2: Add Nodes to Display the Response](#cloud-canvas-cloud-gem-aws-http-get-sc-display-response)
+ [Step 3: Add Nodes to Display the Success or Failure of the Operation](#cloud-canvas-cloud-gem-aws-http-get-sc-display-success-or-failure)
+ [Step 4: Perform a Test GET](#cloud-canvas-cloud-gem-aws-http-get-sc-test)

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

### Step 3: Add Nodes to Display the Success or Failure of the Operation

The next nodes you add report whether the GET succeeded or failed.

**To display the success or failure of the GET operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorHTTPNotificationsBus**.

1. Drag **OnError** onto the canvas, dropping it beneath the rest of the connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Out of **Node Palette**, **Utilities**, **Debug**, drag a **Print** node to a spot right of the **OnError** and **OnSuccess** nodes.

1. Wire the **Out** pins of both **OnError** and **OnSuccess** to the **In** pin of the new **Print** node.

1. Wire the **String** pins of both **OnError** and **OnSuccess** to the **Value** pin of the new **Print** node. At this point your canvas should resemble the image below:
![[A Script Canvas graph that performs an HTTP GET operation]]

1. Save the canvas under a name such as `MyHttpGetTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.

### Step 4: Perform a Test GET

With the graph built, attach it to an entity and run a test.

**To test HTTP GET**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **myhttpgettest (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports that the operation succeeded and prints the response, as in the example below. The example's JSON output has been formatted for easier reading.

```
   general.enter_game_mode
   Returned:
   (Found resource management based identity pool %s.) - us-east-1:guid
   (Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
   (CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
   Disable Accelerators
   (Script Canvas) - Success!
   (Script Canvas) - 200.000000
   (Script Canvas) - text/html
   (Script Canvas) - <!doctype html>
   <html>
   <head>
       <title>Example Domain</title>
```

<meta charset="utf-8" />
       <meta http-equiv="Content-type" content="text/html; charset=utf-8" />
       <meta name="viewport" content="width=device-width, initial-scale=1" />
       
       body {
           background-color: #f0f0f2;
           margin: 0;
           padding: 0;
           font-family: "Open Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;

}
       div {
           width: 600px;
   (Script Canvas) -
   {
     "date": "Mon, 23 Apr 2018 20:42:03 GMT",
     "etag": ""1541025663+gzip+ident"",
     "expires": "Mon, 30 Apr 2018 20:42:03 GMT",
     "last-modified": "Fri, 09 Aug 2013 23:54:35 GMT",
     "vary": "Accept-Encoding",
     "x-cache": "HIT",
     "cache-control": "max-age=604800",
     "content-type": "text/html",
     "content-length": "1270",
     "via": "network_information",
     "connection": "keep-alive",
     "server": "server_information"
   }
   ```

## Invoking an AWS Lambda Function from Script Canvas

### Invoking an AWS Lambda Function from Script Canvas

To call an AWS Lambda function, reach for the **InvokeAWSLambda** node.

**Note**
The example Lambda function used throughout this tutorial ships with Lumberyard. If you'd rather supply your own Lambda function, see [Making a Custom Lambda Function Available to Script Canvas](cloud-canvas-cloud-gem-aws-lambda-sc-adding.md).

**Topics**
+ [Prerequisites](#cloud-canvas-cloud-gem-aws-lambda-sc-prerequisites)
+ [Step 1: Add Nodes to Invoke an AWS Lambda Function](#cloud-canvas-cloud-gem-aws-lambda-sc-step-1-add-nodes)
+ [Step 2: Add Nodes to Display the Result](#cloud-canvas-cloud-gem-aws-lambda-sc-step-2-display-the-result)
+ [Making a Custom Lambda Function Available to Script Canvas](cloud-canvas-cloud-gem-aws-lambda-sc-adding.md)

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

### Step 2: Add Nodes to Display the Result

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
![[Example Script Canvas graph that invokes a Lambda function]]

1. Save the file under a name such as `MyLambdaFunctionTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the **Script Canvas** editor.

### Step 3: Test the Lambda Function

With the graph built, attach it to an entity and run the script.

**To test the Lambda function**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within the **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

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

## Downloading a File from Amazon S3 with Script Canvas

### Downloading a File from Amazon S3 with Script Canvas

Script Canvas lets you pull a file out of an Amazon S3 bucket through the **AWSBehaviorS3Download** node.

**Topics**
+ [Step 1: Prepare a Test File for Download](#cloud-canvas-cloud-gem-aws-s3-download-sc-prepare)
+ [Step 2: Add Nodes to Download a File from Amazon S3](#cloud-canvas-cloud-gem-aws-s3-download-sc-add-nodes)
+ [Step 3: Add Nodes to Display the Result](#cloud-canvas-cloud-gem-aws-s3-download-sc-display-result)
+ [Step 4: Test Download the File from Amazon S3](#cloud-canvas-cloud-gem-aws-s3-download-sc-test)

### Step 1: Prepare a Test File for Download

The procedure below has you push a file up to Amazon S3 so that a Script Canvas script can later pull it back down.

**To prepare a test file for download from Amazon S3**

1. Using a text editor, make a plain text file and save it under the name `downloadtest.txt`.

1. Using a text editor, open the `lumberyard_version\dev\Cache\CloudGemSamples\pc\user\AWS\user-settings.json` file.

1. Within `user-settings.json`, find the Amazon S3 name belonging to the `CloudGemAWSScriptBehaviors.s3nodeexamples` bucket. That bucket name sits in the `PhysicalResourceId` attribute's string, as shown here:

```
   "CloudGemAWSScriptBehaviors.s3nodeexamples": {
       "PhysicalResourceId": "cgsamples14-221-cgsamples14-221dep-s3nodeexamples-16ud5gt53zjx7",
       "ResourceType": "AWS::S3::Bucket"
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
****
[[See the AWS documentation website for more details]]

1. Hold **Shift** in the **Variable Manager** and drag **Variable 1 AWSBehaviorS3Download** onto the canvas, which creates the **Get Variable 1** node. (Alternatively, drag **AWSBehaviorS3Download** to the canvas and pick **Get Variable** from the drop-down menu.)

1. Wire the **Out** pin of **On Graph Start** to the **In** pin of **Get Variable 1**.

1. Within the **Node Palette**, open **AWS**, **AWSBehaviorS3Download**.

1. Place the **Download** node on the canvas to the right of **Get Variable 1** by dragging it.

1. Wire the **Out** pin of **Get Variable 1** to the **In** pin of the **Download** node.

1. Wire the **AWSBehaviorS3Download** pin of **Get Variable 1** to the **AWSBehaviorS3Download:0** pin of the **Download** node.

### Step 3: Add Nodes to Display the Result

To observe whether the operation worked, add **AWSBehaviorS3DownloadNotificationBus** nodes plus a **Print** node to the graph. They listen for `AWSBehaviorS3DownloadNotificationBus` events and surface the outcome in the Lumberyard console window.

**To display the success or failure of the download operation in the console window**

1. Within the **Node Palette**, open **AWS, AWSBehaviorS3DownloadNotificationBus**.

1. Drag **OnError** onto the canvas and set it beneath the three already-connected nodes.

1. Drag **OnSuccess** onto the canvas and set it below the **OnError** node.

1. Within the **Node Palette**, open **Utilities**, **Debug** and drag **Print** to the right of the two **AWSBehaviorS3DownloadNotificationBus** nodes on the canvas. The **Print** node writes messages into the Lumberyard Editor console.

1. Wire the **Out** pins of the **AWSBehaviorS3DownloadNotificationBus** **OnError** and **OnSuccess** nodes to the **In** pin of **Print**.

1. Wire the **String** pins of the **AWSBehaviorS3DownloadNotificationBus** **OnError** and **OnSuccess** nodes to the **Value** pin of **Print**. At this point your canvas should resemble the image below:
![[A Script Canvas graph that downloads a file from Amazon S3]]

1. Save the canvas under a name such as `MyS3DownloadTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the **Script Canvas** editor.

### Step 4: Test Download the File from Amazon S3

With the graph built, attach it to an entity and run a test.

**To test downloading a file from Amazon S3**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built - for instance, **mys3downloadtest (Script Canvas)** - and then click **OK**.

1. Should the Lumberyard console window not yet be open, press ~ or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports success like this.

```
   (Script Canvas) - File Downloaded
   ```

The `s3downloadtest` file gets downloaded into the `lumberyard_version\dev` directory.

## Generating an Amazon S3 Presigned URL With Script Canvas

### Generating an Amazon S3 Presigned URL With Script Canvas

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
****
[[See the AWS documentation website for more details]]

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
![[A Script Canvas graph that presigns a URL for an object in Amazon S3]]

1. Save the canvas under a name such as `MyS3PresignTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.

### Test Generate a Presigned URL

With the graph built, attach it to an entity and run a test.

**To test the presigned Amazon S3 URL**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **mys3presigntest (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The console reports that the operation succeeded, as in the example below.

```
   (Script Canvas) - 
   ```
