# Creating Multiple Asset Bundles: Creating Multiple Asset Bundles, Prerequisites, Create a second level

<a id="source-creating-multiple-asset-bundles"></a> <a id="source-creating-multiple-asset-bundles-1"></a> <a id="source-prerequisites-1"></a> <a id="source-create-a-second-level"></a>

****

| --- |
| This walkthrough hasn't been refreshed for the reworked Starter Game project that shipped with Lumberyard 1.25. A fuller revision is in progress. |

Getting started with the asset bundling system to ship a game release is the job of the [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) walkthrough. What that first pass leaves out, though, is the scenario most titles actually hit. Here you'll learn the bundling workflow for a common case: games that fetch extra content once the player is already in. The walkthrough demonstrates assembling a release build whose game levels each sit in their own asset bundles, stripped of the base game's contents.

Three areas get covered in this topic:
+ Bringing a fresh level plus some basic content into the Starter Game project.
+ Carving the assets into several bundles, one per game level.
+ Running that new build both with and without the extra bundles attached.

### Prerequisites

Finishing [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) is a prerequisite for this walkthrough. With that tutorial behind you, the following should already be on hand:
+ A bundled release of Starter Game located at `%USERPROFILE%\StarterGameRelease`
+ The `startergame_pc.assetlist` and `engine_pc.assetlist` asset list files used to generate the starter game asset bundles.

Some familiarity with the [Amazon Lumberyard Asset List Comparison Operations](../amazon-lumberyard-asset-list-comparison-operations/asset-list-delta-comparison-operation.md) will serve you well here too.

### Create a second level

This stretch of the walkthrough has you author a new Starter Game level that shows a static scene holding just one entity.

1. Start the editor and make a second level, giving it the name **level2**.

1. Add a camera by right-clicking in the viewport and picking **Create camera entity from view**.

1. Place an object in front of the camera. To get the object you add positioned right, you may have to dolly the perspective view back a little so the camera's view frustum is fully visible and you can judge where the object belongs.

1. Right-click in the viewport somewhere inside the camera frustum and pick **Create entity** to spawn a fresh entity in the level.

1. Within the Asset Browser view, look up the **am_rock_boulder_01.cgf** mesh.

1. Drop the boulder mesh onto the entity you just created.

1. Run your game inside the editor to confirm the boulder is visible from the camera's spot. Pick **Game** > **Play Game** (Ctrl-G). If the boulder isn't in frame, reposition it with the editor's **Move** tool until it sits inside the camera's view.

1. Save the level with **File** > **Save** (Ctrl-S).

1. Export the level by choosing **Game** > **Export to Engine** (Ctrl-E).

1. Close the editor.
