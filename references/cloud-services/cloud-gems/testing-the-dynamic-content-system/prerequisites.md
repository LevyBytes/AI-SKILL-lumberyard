# Testing the Dynamic Content System: Testing the Dynamic Content System, Prerequisites, Data Preparation, Running the Test, Diagnosing Failures

<a id="source-testing-the-dynamic-content-system"></a> <a id="source-testing-the-dynamic-content-system-1"></a> <a id="source-prerequisites"></a> <a id="source-data-preparation"></a> <a id="source-running-the-test"></a> <a id="source-diagnosing-failures"></a>

A simple level named **DynamicContentTest** ships with Lumberyard so you can confirm the dynamic content system behaves as expected. You will find this level under the `dev\CloudGemSamples\Levels\CloudGemTests\DynamicContentTest` directory.

### Prerequisites

Any cloud gem test depends on a deployment that already holds the resources you need. Those resources come from the **Cloud Canvas Resource Manager**. Step-by-step guidance on building them lives in [Initializing Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-initialize.md).

During this test you will probably act as both the content author and the game client. Since the editor favors loose files over `.pak` files, running the engine in game client mode rather than editor mode is often preferable. Updated data will not win out at run time while the engine runs in editor mode. Should you nonetheless want to test from editor mode, switch this behavior by issuing the console command `sys_PakPriority=1` before the test begins. Once testing wraps up, return the editor to its default preference for loose files by entering the console command `sys_PakPriority=0`.

Running the level as a game client requires exporting the mappings from your deployment stack into your `\dev\project_name\Config` directory. Beginning with Lumberyard 1.11, the player game client and the game server each get their own exported mappings so the resources visible to each can be told apart. To do the export, pick your deployment within **Cloud Canvas Resource Manager** and click **Export Mapping**. The resulting files are named `<deployment_name>.player.awsLogicalMappings.json` and `<deployment_name>.server.awsLogicalMappings.json`.

Once a mapping sits in the `Config` directory, it becomes usable whenever you launch a game launcher such as `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`. When several mappings exist, point the launcher at the one you want with the `-cc_override_resource_map <mappings_file>` option. See [Selecting a Deployment with a PC Launcher](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-testing-different-mappings.md#cloud-canvas-testing-different-mappings-selecting-a-deployment-pc-launcher) for further detail.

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

1. Launch the **DynamicContentTest** level. On startup, the most recent message you typed into the game properties file should appear ("LOCAL DATA" from step 6 of [Data Preparation](prerequisites.md)).

1. Select **Update**. Expect the change to show up within 3 to 10 seconds, depending on how long the Lambda function takes.

### Diagnosing Failures

To diagnose a failure, work out how far along the processing chain your updated data actually traveled.
