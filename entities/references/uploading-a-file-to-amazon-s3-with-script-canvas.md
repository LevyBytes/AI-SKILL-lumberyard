# Uploading A File To Amazon S3 With Script Canvas, Decoding A Url With Script Canvas, Testing The Dynamic Content System, Cloud Gem Framework ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Uploading a File to Amazon S3 with Script Canvas; Decoding a URL with Script Canvas; Testing the Dynamic Content System; Cloud Gem Framework; Building the Menus for the Player Account Cloud Gem.

## Uploading a File to Amazon S3 with Script Canvas

### Uploading a File to Amazon S3 with Script Canvas

Script Canvas lets you push a file from your machine into an Amazon S3 bucket of your choosing through the **AWSBehaviorS3Upload** node. When the object you name already exists, it gets replaced.

**Topics**
+ [Step 1: Add Nodes that Upload a File to Amazon S3](#cloud-canvas-cloud-gem-aws-s3-upload-sc-add-nodes)
+ [Step 2: Add Nodes to Display the Result](#cloud-canvas-cloud-gem-aws-s3-upload-sc-display-result)
+ [Step 3: Test Upload a File to Amazon S3](#cloud-canvas-cloud-gem-aws-s3-upload-sc-test)
+ [Step 4: Verify the Upload](#cloud-canvas-cloud-gem-aws-s3-upload-sc-verify)

### Step 1: Add Nodes that Upload a File to Amazon S3

The procedure below walks you through building a Script Canvas graph that sends a file to Amazon S3. For its example it relies on the `lumberyard_version\dev\Cache\CloudGemSamples\pc\cloudgemsamples\levels\awsbehaviorexamples\testdata\s3example.txt` file that comes bundled with Lumberyard.

**To upload a file to Amazon S3**

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Within the **Node Palette**, open **Utilities** and drag **On Graph Start** onto the canvas.

1. Over on the right in **Variable Manager**, click **Create Variable**.

1. Into the **Variable Type** search box, type **AWSBehaviorS3Upload**, or scroll until you reach **AWSBehaviorS3Upload**.

1. Select **AWSBehaviorS3Upload**. **Node Inspector** then shows **AWSBehaviorS3Upload** **Variable**, whose variable defaults to the name **Variable 1**.

1. Inside **Node Inspector**, open **AWSBehaviorS3Upload** to reveal the input fields. Enter the values from the following table into their matching boxes. `KeyName` is the name the file will carry on Amazon S3.
****
[[See the AWS documentation website for more details]]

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
![[A Script Canvas graph that uploads a file to Amazon S3]]

1. Save the canvas under a name such as `MyS3UploadTest.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.

### Step 3: Test Upload a File to Amazon S3

With the graph built, attach it to an entity and run the script.

**To test uploading to Amazon S3**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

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
   "CloudGemAWSScriptBehaviors.s3nodeexamples": {
       "PhysicalResourceId": "cgsamples14-221-cgsamples14-221dep-s3nodeexamples-16ud5gt53zjx7",
       "ResourceType": "AWS::S3::Bucket"
   ```

1. From Lumberyard Editor, choose **AWS**, **Open AWS Console**, **S3**.

1. Within the Amazon S3 management console, open the bucket you pinpointed in step 2.

1. The `s3uploadtest.txt` file shows up in the bucket.

## Decoding a URL with Script Canvas

### Decoding a URL with Script Canvas

The **AWSBehaviorURL** **Decode** node in Script Canvas turns an encoded URL back into a plain one, like the example here:

```
http%3A%2F%2Fwww.example.com%2Fpage.html
```

Decoding swaps every escape sequence back for its ordinary character, producing output like this:

```
http://www.example.com/page.html
```

**Topics**
+ [Step 1: Add Nodes to Decode a URL](#cloud-canvas-cloud-gem-aws-url-decode-sc-add-nodes)
+ [Step 2: Add Nodes to Display the Result](#cloud-canvas-cloud-gem-aws-url-decode-sc-display-result)
+ [Step 3: Test the URL Decoder](#cloud-canvas-cloud-gem-aws-url-decode-sc-test)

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
![[A Script Canvas graph that decodes a URL]]

1. Save the canvas under a name such as `MyUrlDecoder.scriptcanvas`. By default these files land in the `lumberyard_version\dev\project_name\scriptcanvas` directory.

1. Close the Script Canvas editor.

### Step 3: Test the URL Decoder

With the graph built, attach it to an entity and run a test.

**To test the URL decoder**

1. Inside Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. Within **Entity Inspector**, click **Add Component**.

1. Beneath **Scripting**, click **Script Canvas** to attach a **[Script Canvas](component-script-canvas.md)** component to the entity.

1. Beneath **Script Canvas**, click the browse button (**...**).

1. From the **Pick Script Canvas** dialog box, select the canvas you built — for instance, **myurldecoder (Script Canvas)** — and then click **OK**.

1. Should the Lumberyard console window not yet be open, press **`** or pick **Tools**, **Console** to open it. If it's already open and you'd like a clean slate, press **Ctrl+Shift+C**.

1. Press **Ctrl+G** to launch the level. The decoded URL turns up in the console, as in the example below, where the relevant line is shown in bold.

```
   general.enter_game_mode
   Returned:
   (Found resource management based identity pool %s.) - us-east-1:guid
   (Found resource management based identity pool %s for authenticated access.) - us-east-1:guid
   (CloudCanvas) - Anonymous Credentials pulled successfully for identity pool us-east-1:guid.
   Disable Accelerators
   (Script Canvas) - http://www.example.com/page.html
   SetGlobalState 11->2 'LEVEL_LOAD_TEXTURES'->'RUNNING' 69.1 seconds
   general.exit_game_mode
   ```

## Testing the Dynamic Content System

### Testing the Dynamic Content System

A simple level named **DynamicContentTest** ships with Lumberyard so you can confirm the dynamic content system behaves as expected. You will find this level under the `dev\CloudGemSamples\Levels\CloudGemTests\DynamicContentTest` directory.

### Prerequisites

Any cloud gem test depends on a deployment that already holds the resources you need. Those resources come from the **Cloud Canvas Resource Manager**. Step-by-step guidance on building them lives in [Initializing Cloud Canvas Resource Manager](cloud-canvas-ui-rm-initialize.md).

During this test you will probably act as both the content author and the game client. Since the editor favors loose files over `.pak` files, running the engine in game client mode rather than editor mode is often preferable. Updated data will not win out at run time while the engine runs in editor mode. Should you nonetheless want to test from editor mode, switch this behavior by issuing the console command `sys_PakPriority=1` before the test begins. Once testing wraps up, return the editor to its default preference for loose files by entering the console command `sys_PakPriority=0`.

Running the level as a game client requires exporting the mappings from your deployment stack into your `\dev\project_name\Config` directory. Beginning with Lumberyard 1.11, the player game client and the game server each get their own exported mappings so the resources visible to each can be told apart. To do the export, pick your deployment within **Cloud Canvas Resource Manager** and click **Export Mapping**. The resulting files are named `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json`.

Once a mapping sits in the `Config` directory, it becomes usable whenever you launch a game launcher such as `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`. When several mappings exist, point the launcher at the one you want with the `-cc_override_resource_map <mappings_file>` option. See [Selecting a Deployment with a PC Launcher](cloud-canvas-testing-different-mappings.md#cloud-canvas-testing-different-mappings-selecting-a-deployment-pc-launcher) for further detail.

A button on the test level asks for an update to a predefined dynamic content manifest, and that manifest describes one `.pak` file. Inside the `.pak` file is a reference to a `gameproperties.csv` file. The static data system reads that properties file to surface a property value both to Lua and to a text control that renders the value.

At level startup, the text box shows the property's present value. The update process kicks off when you press the button. While updating, the client polls the dynamic content system for fresh data. Upon finding new data, it pulls it down and shows the updated value.

### Data Preparation

Follow the steps below to produce data the test will treat as "new."

**To prepare data for the test**

1. Within the `dev\CloudGemSamples\StaticData\CSV` directory, open the `gameproperties.csv` file. Its contents resemble the following:

```
   GameProperty,Value
   DynamicMessage,"LOCAL DATA"
   ```

1. Replace the `"LOCAL DATA"` text with whatever string you expect to see after the update completes (for instance, `"UPDATED"`).

1. Save the file.

1. Do one of the following:
   + From a command line prompt, run the command below:

```
   lmbr_aws dynamic-content upload-manifest-content --manifest-path DynamicContentTest.json --staging-status PUBLIC
   ```
   + Or upload the manifest content through the packer tool. The manifest that bundles up `gameproperties.csv` is `DynamicContentTest.json`. You normally won't need to touch `DynamicContentTest.json` when testing. But if you want to guarantee your test holds no leftover test data, set it up like this:

```
   {
       "Files": [
           {
               "bucketPrefix": "",
               "cacheRoot": "@assets@",
               "hash": "",
               "keyName": "gameproperties.csv",
               "localFolder": "StaticData/CSV",
               "outputRoot": "@user@",
               "pakFile": "",
               "platformType": ""
           }
       ],
       "Paks": [
       ]
   }
   ```

At this stage, a `.pak` file is built and uploaded; inside it sit your manifest along with the present version of your `gameproperties.csv` file.

1. Promote the uploads to **PUBLIC** so they become downloadable. If you uploaded through the command line option in the prior step, the `--staging-status PUBLIC` option already handled this for you. If instead the packer tool did your upload, bring up the Cloud Gem Portal via your AWS menu, then within your Dynamic Content Gem drag the ***DynamicContentTest.manifest.pak*** file from the **Private** column over to the **Public** column.

1. Restore your `gameproperties.csv` file's message to `"LOCAL DATA"` or whatever it originally said. Doing so lets you confirm that the updated text actually arrived via the downloaded content.

### Running the Test

With the `gameproperties.csv` file saved to show local data, you are ready to run the test.

**To test the dynamic content system**

1. Launch the **DynamicContentTest** level. On startup, the most recent message you typed into the game properties file should appear ("LOCAL DATA" from step 6 of [Data Preparation](#cloud-canvas-cloud-gem-dc-testing-data-preparation)).

1. Select **Update**. Expect the change to show up within 3 to 10 seconds, depending on how long the Lambda function takes.

### Diagnosing Failures

To diagnose a failure, work out how far along the processing chain your updated data actually traveled.

### Check the .pak File for Upload

Begin by opening the `.pak` file meant for upload using [7-Zip] or another comparable tool. You will find it at `CloudGemSamples\DynamicContent\Paks\DynamicContentTest.shared.pak`. That `.pak` file should hold the `.csv` file the end client was supposed to get. A problem with the `.pak` file means the packing step went wrong and needs redoing. In that case, delete the `.pak` file. Edit your desired message into the `gameproperties.csv` file. Set up `DynamicContentManifest.json` the way the [Data Preparation](#cloud-canvas-cloud-gem-dc-testing-data-preparation) section earlier in this document describes. Run the upload command once more. Finally, verify again that your `.pak` file holds the right `.csv` file and data.

### Check the Downloaded .pak File

When the local `.pak` file you uploaded turns out to be error-free, turn your attention to the downloaded file. That downloaded file resides in your game project's directory (for instance, `CloudGemSamples\pc\user\dynamiccontent\paks\DynamicContentTest.shared.pak`). Examine it exactly as you examined the file in the upload location. If its data matches your expectations, then the client never got the new data. A download failure could cause this, or the data sitting in the Amazon S3 bucket could be wrong. The AWS console lets you inspect the matching files in your Amazon S3 bucket.

Should the downloaded `.pak` file have updated as intended, then one of the issues below may be at play:
+ The dynamic content system itself never reloaded the file.
+ The dynamic content system declined the new data. Verify whether `sys_PakPriority` reads `0`. Editor mode requires you to set it to `1`. The [Prerequisites](#cloud-canvas-cloud-gem-dc-testing-prerequisites) section earlier in this document covers this.
+ The test isn't surfacing the file properly and needs more investigation.

### Test Implementation Details

Both `DynamicContent` and `StaticData` are system components, so there's no need to attach them to the entity in the test level. Because the dynamic content that Lumberyard loads usually outlives any single entity, this example demonstrates the `SystemComponent` approach. The only things on this level's entity are Lua script and test logic.

1. Within the script, the example hooks up to the EBus, brings in the canvas, and then waits on the button event.

Pressing the button makes the code ask for the new manifest. Whatever content that manifest names is then fetched on its own.

2. A `NewPakContentReady` event fires once the content has been fetched.

For this test example, it's already established that the `.pak` file holds game properties data. Trickier implementations might require you to inspect what the file contains.

3. Calling the `UpdateGameProperties()` function tells the static data system to load the `.csv` file.

4. Loading the file fires the `TypeReloaded` event, and that in turn invokes the `UpdateText()` function.

By this stage, the new game property value has been written into the user interface text.

5. Since the example was attached to the `SystemComponent` and the sample could be running inside the editor, the cleanup routine takes the dynamic content out by hand.

## Cloud Gem Framework

### Cloud Gem Framework

****

| --- |
| Both the Cloud Gem Framework and this documentation are preview-release material and may change. Further topics are on the way. |

Standing up sought-after cloud-connected capabilities, dynamic content and leaderboards and daily messages among them, becomes straightforward with the Lumberyard Cloud Gem Framework. Two components make up the Cloud Gem Framework:
+ **Cloud Gem Portal** – A web app through which you visually run and oversee your cloud features (things like scheduling messages, pushing out dynamic content, or removing a fraudulent leaderboard score)
+ **Cloud gems** – Self-contained packages of distinct functionality and assets that bundle everything a game developer needs to fold that functionality into their project, covering both backend and client functionality.

You can ship cloud gems in production right out of the box, and each one arrives with full source code should you wish to tailor its behavior.

**Topics**
+ [Getting Started with the Cloud Gem Framework](cloud-canvas-cgf-getting-started.md)
+ [Creating a Cloud Gem](cloud-canvas-cgf-getting-started-create-gem.md)
+ [Getting Started With Game Development on the Cloud Gem Portal](cloud-canvas-cgf-cgp-dev-gs.md)
+ [Lambda Language Support in the Cloud Gem Framework](cloud-canvas-cgf-lambda-languages.md)
+ [Making HTTP Requests Using the Cloud Gem Framework](cloud-canvas-cgf-http-requests.md)
+ [Cloud Gem Framework Resource Manager Hooks](cloud-canvas-cloud-gem-framework-ccrm-hooks.md)
+ [Running AWS API Jobs Using the Cloud Gem Framework](cloud-canvas-cgf-aws-api-jobs.md)
+ [AWS Behavior Context Reflections](cloud-canvas-cgf-aws-behavior-context-reflections.md)
+ [Adding AWS Resources to a Cloud Gem](cloud-canvas-cgf-adding-aws-resources.md)
+ [Cloud Gem Framework Service API](cloud-canvas-cgf-service-api.md)
+ [Using the Cloud Gem Framework Command Line](cloud-canvas-command-line-cgf.md)
+ [Using Shared Code](cloud-canvas-cgf-shared-code.md)
+ [Cloud Gem Framework and Resource Manager Versioning](cloud-canvas-cgf-rm-versioning.md)
+ [Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework](cloud-canvas-cgf-updating-projects-gems.md)

## Building the Menus for the Player Account Cloud Gem

### Building the Menus for the Player Account Cloud Gem

To construct the menus, draw on the code for `CloudGemPlayerAccountRequestBus` and `CloudGemPlayerAccountNotificationBusHandler` found in the `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h` file. Bear these points in mind:
+ The bulk of the EBus events wrap Amazon Cognito user pool API operations. For the Amazon Cognito API reference, see [Amazon Cognito Identity Provider].

+ To get the user name of whoever is currently logged in, call the `GetCurrentUser` function, which pairs with an `OnGetCurrentUserComplete` event. Neither this function nor its EBus event belongs to the Amazon Cognito user pool API, yet most API calls depend on them.

+ The `GetCurrentUser` function additionally loads the returned credentials and caches them within the gem's system component. That makes later `GetCurrentUser` calls quicker.

+ Signing in likewise caches the player's credentials within the gem's system component.

To read about Player Account Cloud Gem functions covering account creation, password recovery, signing in and out, and account management, see [Player Account Cloud Gem Implementation Details](cloud-canvas-cloud-gem-player-account-details.md).
