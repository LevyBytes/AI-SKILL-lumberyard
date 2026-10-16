# Testing the Dynamic Content System: Check the .pak File for Upload, Check the Downloaded .pak File, Test Implementation Details

<a id="source-check-the-pak-file-for-upload"></a> <a id="source-check-the-downloaded-pak-file"></a> <a id="source-test-implementation-details"></a>

Begin by opening the `.pak` file meant for upload using [7-Zip] or another comparable tool. You will find it at `CloudGemSamples\DynamicContent\Paks\DynamicContentTest.shared.pak`. That `.pak` file should hold the `.csv` file the end client was supposed to get. A problem with the `.pak` file means the packing step went wrong and needs redoing. In that case, delete the `.pak` file. Edit your desired message into the `gameproperties.csv` file. Set up `DynamicContentManifest.json` the way the [Data Preparation](prerequisites.md) section earlier in this document describes. Run the upload command once more. Finally, verify again that your `.pak` file holds the right `.csv` file and data.

### Check the Downloaded .pak File

When the local `.pak` file you uploaded turns out to be error-free, turn your attention to the downloaded file. That downloaded file resides in your game project's directory (for instance, `CloudGemSamples\pc\user\dynamiccontent\paks\DynamicContentTest.shared.pak`). Examine it exactly as you examined the file in the upload location. If its data matches your expectations, then the client never got the new data. A download failure could cause this, or the data sitting in the Amazon S3 bucket could be wrong. The AWS console lets you inspect the matching files in your Amazon S3 bucket.

Should the downloaded `.pak` file have updated as intended, then one of the issues below may be at play:
+ The dynamic content system itself never reloaded the file.
+ The dynamic content system declined the new data. Verify whether `sys_PakPriority` reads `0`. Editor mode requires you to set it to `1`. The [Prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-testing.md#cloud-canvas-cloud-gem-dc-testing-prerequisites) section earlier in this document covers this.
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


Prerequisites: [owning section or bus context](prerequisites.md).
