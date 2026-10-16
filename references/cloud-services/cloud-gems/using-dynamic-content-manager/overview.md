# Using Dynamic Content Manager: Using Dynamic Content Manager, Actor, Setting Up Actor Entities, Animgraph ..., Overview, Using Dynamic Content Manager

<a id="source-using-dynamic-content-manager-actor-setting-up-actor-entities-animgraph-"></a> <a id="source-overview"></a> <a id="source-using-dynamic-content-manager"></a> <a id="source-using-dynamic-content-manager-1"></a>

Through AWS, the pairing of the Dynamic Content Cloud Gem with its Dynamic Content Manager lets you run your game's dynamic content updates. What the Manager does is build manifests and packages, slot files into those packages, and push the manifest plus the packages up to the AWS Cloud — keeping your clients stocked with the newest content for your game.

**Topics**
+ [Managing Dynamic Content Packages](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-managing-packages.md)
+ [Updating Dynamic Content](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-updating.md)
+ [Using the Dynamic Content Command Line](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-lmbr-aws.md)
+ [Testing the Dynamic Content System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-testing.md)
+ [Dynamic Content Engineering Details](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-engineering.md)

**Prerequisites**
This tutorial takes the following as given:
+ Your Lumberyard project has the Dynamic Cloud Gem turned on (in the [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md), pick **Cloud Gem Dynamic Content**).
+ You've stood up a project stack and a deployment stack in [Cloud Canvas Resource Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-ui-rm-overview.md) carrying the `CloudGemDynamicContent` resource group.

**Note**
Without a deployment that includes the `CloudGemDynamicContent` resource group, the **Dynamic Content Manager** interface stays greyed out.

**To use the Dynamic Content Manager to upload dynamic content**

1. From Lumberyard Editor, choose **AWS**, **Cloud Canvas**, **Dynamic Content Manager**.
Illustration: Dynamic Content Manager ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. Within **Dynamic Content Manager**, click **Create a new manifest**.
Illustration: Create a manifest ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

A manifest is the file that tracks which dynamic content files you ship to customers. What it records is:
   + Which content files have changed on your machine
   + Which files belong to any file packages
   + How your local packages differ from the cloud packages staged for delivery to customers
   + Which operating systems and devices this manifest targets

Make as many manifests as you need. For instance, you might build dedicated manifests for distinct asset types.

1. Pick a name for the manifest. Let the name signal what the manifest is for.

1. Select whichever target operating systems and devices you'd like this manifest to cover.

1. A freshly created manifest starts out empty, holding no files or packages.
Illustration: Add files ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Click **Add Files** or **Add Folder** and pick one of the target operating systems.
Illustration: Select OS ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. From the file browser, pick the files you'd like to put into the manifest.
Illustration: Choose files for the manifest ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Since the raw assets may not be in a shape your game can read, the file browser opens straight to your game project's asset cache. Your game's OS, for example, might call for textures in `.dds` format while the source asset for a texture is a `.png` file. Because the Asset Processor converts files into the right format and tucks them into the asset cache, the asset cache is the safest place to grab from. That said, if you've processed assets somewhere else on your file system, nothing stops you from pulling those in.

**File Warnings**
Should the files you picked be unsupported by either the current manifest or the OS you selected, you get a warning to that effect.
Illustration: Operating system not supported ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

Should the files you picked be absent from your game project's asset cache (and so never run through the Asset Processor), you get notified of the error.
Illustration: Selected files not in asset cache ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).

1. The files you added to the manifest appear in the left pane of **Dynamic Content Manager**. You can add files for various target operating systems and order them by name, OS, or status. With some files in the file manager, select one or more and remove them — either by right-clicking them or by clicking **Remove Files**.
Illustration: Create a new package ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md)).


Prerequisites: [coupled procedure, setup or caveats 71–129](create-sign-and-upload-content-packages.md).
