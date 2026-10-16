# Converting Slices with the Slice Upgrade Pipeline

<a id="source-converting-slices-with-the-slice-upgrade-pipeline"></a> <a id="source-converting-slices-with-the-slice-upgrade-pipeline-1"></a> <a id="source-when-do-i-use-the-slice-upgrade-pipeline"></a> <a id="source-how-do-i-convert-my-slices-using-the-slice-upgrade-pipeline"></a> <a id="source-troubleshooting-the-slice-upgrade-pipeline"></a>

With v1.23, Amazon Lumberyard rolled out a new file format for component slices. Concretely, the override data carried in data patches is now kept in human-readable XML rather than as a hexadecimal byte stream. That helps when you run diff and merge operations against your slice files, and it makes the versioning system for your serialized components more robust. To convert slice files to the newest slice file format automatically, use the Slice Upgrade Pipeline.

**Note**
For more detail on this new data patch format, complete with an example, see [Anatomy of a Slice Data Patch](../anatomy-of-a-slice.md).

### When do I use the Slice Upgrade Pipeline?

Reach for the Slice Upgrade Pipeline in Lumberyard v1.23 or later whenever you are:
+ Bringing in a slice that was saved under an older revision of the slice file format.
+ Installing a fresh version — v1.23, say — or any Lumberyard build that alters the slice file format.
+ Seeing Asset Processor logs report that your project holds slices needing an upgrade. When that happens, the log shows a warning along these lines:

```
  This slice file is out of date: C:\lumberyard_version\dev\MyGame\slices\myslice.slice 
  To enable automatic upgrades:
  In the settings file SliceBuilderSettings.json, set EnableSliceConversion to true and restart Asset Processor
```

**Note**
Right now, this pipeline will not update your slices when you change your component serialization. To do that, run the **Resave All Slices** command from the **File** menu in Lumberyard Editor.

Upgrading your slice assets sooner rather than later matters, because:
+ In upgraded slice assets, you can read, edit, and merge data patches more efficiently.
+ Upgrading lets you take advantage of the new TypeChange and NameChange class builders while versioning your components. For more on the component versioning system, see [Versioning your Component Serialization](../../../engine-apis/reflection-and-serialization/versioning-your-component-serialization/overview.md).
+ Putting off the upgrade raises your odds of losing data down the road when you change how your components serialize. For more about that hazard, see [Avoiding Data Loss when Serializing Component Data](../../../engine-apis/reflection-and-serialization/avoiding-data-loss-when-serializing-component-data/serialization-data-safety-through-version-1-22.md).

**Note**
From Lumberyard v1.23 onward, any slice whose data patches still use the old format gets updated automatically the moment changes are pushed to it — and that holds true no matter how the slice conversion setting is configured.

### How do I convert my slices using the Slice Upgrade Pipeline?

Turn on the Slice Upgrade Pipeline and restart Asset Processor so your slice files convert to the new format.

**Perform the following steps:**

1. Make sure every source slice file is writable.
   + On Perforce, recursively check out all the slice files you intend to upgrade with this Perforce command: p4 edit ...\*.slice

Any read-only slices that Perforce does not track have to be switched to read-write by hand.

1. Switch on deep slice resaving in the `SliceBuilderSettings.json` file, which lives in your root dev directory. Open it and set **EnableSliceConversion** to **true**. That option starts out disabled by default.

1. Restart Asset Processor.

1. Close Lumberyard Editor.

1. From the Windows taskbar, right-click Asset Processor and choose **Quit**, or press **Ctrl+Q**.

1. Relaunch the project or branch you are working on. Asset Processor comes up on its own.

1. On Asset Processor's **Tools** tab, kick off a **Full Scan** of assets.
Illustration: Click Start Scan for Asset Processor to find all the slice files to convert to the new format. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-slice-upgrade-process.md)).
**Note**
For more on working with Asset Processor, see [Using Asset Processor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-processor.md).

1. Open the Asset Processor logs and verify that no warnings report slice files as out of date or failed to convert.

Once you have run these steps — and as long as the Slice Upgrade Pipeline stays enabled with Asset Processor running — any slice you copy or pull into the project gets converted to the new format automatically by Asset Processor. There is no need for another restart and full scan in that case.

### Troubleshooting the Slice Upgrade Pipeline

Check the Asset Processor logs for slice files that failed to convert or threw warnings. The sections below cover problems you may run into.
