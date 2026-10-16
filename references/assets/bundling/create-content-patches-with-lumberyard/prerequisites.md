# Create content patches with Lumberyard

<a id="source-create-content-patches-with-lumberyard-creating-multiple-asset-bundles-az-event"></a> <a id="source-overview"></a> <a id="source-create-content-patches-with-lumberyard"></a> <a id="source-create-content-patches-with-lumberyard-1"></a> <a id="source-prerequisites"></a> <a id="source-add-a-gem-and-modify-the-level"></a>

****

| --- |
| This tutorial has fallen out of date for the new Starter Game project that shipped with Lumberyard 1.25. We're working to revise it and provide better, more comprehensive instructions.  |

This tutorial demonstrates a bundling process built to simulate a patch update onto existing content. In it, you create a set of bundles that stands in for a content patch: the patch itself, plus a new version of the software meant to be distributed with the patch already in place. Whatever shifted since that first set of bundles went out is all the update bundle carries. This topic covers:
+ Repointing an asset reference at a new asset that wasn't bundled previously.
+ Creating an updated asset bundle carrying only updated or new assets.
+ Running the new release build against the new bundles.

### Prerequisites

To work through this tutorial, you should already have completed the [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) and [Creating Multiple Asset Bundles](../creating-multiple-asset-bundles/prerequisites.md) tutorials. You should have:
+ A bundled release of Starter Game located at `%USERPROFILE%\StarterGameRelease`
+ The `startergame_pc.assetlist` file used to generate the starter game content bundle.
+ The `dlc_level2.seed` seed list file used to generate the asset list for the level content bundle.
+ The `dlc_level2_pc.assetlist` file used to generate the additional level content bundle.

### Add a gem and modify the level

For this tutorial, you'll modify the `level2` level created in the previous one. You'll also bring a new asset-only gem into the Starter Game project, to show how to update auxiliary content on top of pushing direct changes into a bundle.

1. Open the Project Configurator, confirm that the Starter Game is selected, and choose **Enable Gems**.
Illustration: Selecting the 'Enable Gems' button for the Starter Game in Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-content-patches.md)).

1. In the search bar, search for the term *primitive*. The **Primitive Assets** gem should turn up in the results list. Tick its checkbox so the Starter Game picks it up, then choose **Save**.
Illustration: Searching for 'primitive', then selecting the 'Primitive Assets' gem, followed by a 'Save' action. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-content-patches.md)).
**Note**
Since **Primitive Assets** is an asset-only gem, no recompilation of your game's code is called for. Had you brought in a gem with a code component instead, your game's **profile** and **release** builds would both need rebuilding, and you'd ship the fresh binaries alongside the patch. See the [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) for build instructions and where the release binaries need to be located.

1. Open the Lumberyard Editor, then open the `level2` you created in the [previous tutorial.](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-multiple-bundles.md)

1. Add a new entity to the level and assign it the `_box_1x1.fbx` mesh.

1. Somewhere within the frustum of the camera, right-click in the viewport and choose **Create entity**.

1. In the Asset Browser, search for `_box_1x1.fbx`.

1. Drag the `_box_1x1.fbx` mesh onto the entity you just created in the level.

If you'd like a visual refresher on the editor UI for these steps, see [Creating Multiple Asset Bundles](../creating-multiple-asset-bundles/prerequisites.md).

1. Save the level through **File** > **Save** (Ctrl-S) on the main menu.

1. Export the level through **Game** > **Export to engine** (Ctrl-E) on the main menu.

1. Close the Lumberyard Editor.
