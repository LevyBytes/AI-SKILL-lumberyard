# Animation Editor File Types: Animation Editor File Types, Files Types, File Types Required for Animation Graphs, Saving Animation Editor Files

<a id="source-animation-editor-file-types"></a> <a id="source-animation-editor-file-types-1"></a> <a id="source-files-types"></a> <a id="source-file-types-required-for-animation-graphs"></a> <a id="source-saving-animation-editor-files"></a>

As you bring `.fbx` files in from your DCC into Lumberyard Editor, Asset Processor produces the files you'll use within the **Animation Editor**. The walkthrough below illustrates how these file types come to be created and modified. For more on processing files for characters and animations, see [Customize FBX asset export with FBX Settings](../assets/fbx/customize-fbx-asset-export-with-fbx-settings.md).

`Illustration: See an overview of how Animation Editor files are created and processed in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-file-types.md)).(animation-editor-asset-processor-files.png)`

These are the file types the **Animation Editor** uses:

### Files Types

As `.fbx` files are imported into Lumberyard, Asset Processor produces these file types for the **Animation Editor**:
+ `.actor` files appear whenever the `.fbx` file carries at least one bone. Your character's skinned mesh is what you'll want as your `.actor` file, since the `.actor` file is the character that shows the animation.
+ `.motion` files appear whenever a boned `.fbx` file carries at least one keyframe. If animation keyframes exist in your `.fbx` file, a `.motion` file results. Your `.motion` files hold the animations you add to a motion set before building your animation graph.
+ `.mtl` files appear whenever the `.fbx` file carries at least one material, which holds for most DCC tools. Should you edit the material in the **Material Editor**, the `.mtl` file stops being a child of the `.fbx` file and instead sits as a sibling in the `.fbx` file's source directory. Further edits to the `.mtl` file are possible through a text editor or the **Material Editor**.

Whenever a `.motion` file gets created, an `.actor` file is created right along with it. Typically the `.actor` file you'll reach for in the **Animation Editor** is your DCC's exported bind-pose skinned mesh. Stay aware of which skinned mesh is destined to serve as your `.actor` file inside the editor. Heading into the **FBX Settings** tool lets you delete whichever actor files are surplus.

### File Types Required for Animation Graphs

As you build an animation graph in the **Animation Editor**, that graph must include these files:
+ `.actor`
+ `.motion`
+ `.motionset`
+ `.animgraph`

### Saving Animation Editor Files

When you save your project inside the **Animation Editor**, a `.workspace` file is produced. The workspace captures the actor, motion, motion set and animation graphs currently in play. Reopening a workspace has the **Animation Editor** load those files so you can resume right where you stopped.

**To save your workspace**
+ In the **Animation Editor**, choose **File**, and then choose one of the following:
  + **Save Workspace**
  + **Save Workspace As**

As `.actor` and `.motion` files are saved, the **Animation Editor** writes an `.assetinfo` file beside the source `.fbx` file. Within that `.assetinfo` file live the configuration and settings tied to those `.actor` and `.motion` files.

For `.actor` files, the saved settings cover the actor name, motion extraction node, excluded bounds, collision mesh setup, and mirror setup.

For `.motion` files, the saved settings cover the motion extraction capture height option and motion events.

**To save `.actor` and `.motion` files:**
+ In the **Animation Editor**, do one of the following:
  + Click **Save All** to saves any changes made to the `.actor`, `.motion`, `.motionset`, and `.animgraph` files. A dialog box prompts you to choose which files to save.
  + Click **Save Workspace** to saves your current workspace. If you don't have a workspace saved, a dialog box appears so that you can name your workspace and save it to your preferred directory.
  + Click **Save Workspace As** to saves your workspace with a different name or to another directory.
  + To save motion files individually, click the save icon in the **Motions** pane.
  + To save actor files individually, click the save icon in the **Actor Manager** pane.
