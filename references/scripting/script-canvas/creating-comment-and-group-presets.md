# Creating Comment and Group Presets

<a id="source-creating-comment-and-group-presets-using-container-types-arrays-and-maps-script-canvas-tags-for-az-code-generator-dynamic-data-slots-"></a> <a id="source-overview"></a> <a id="source-creating-comment-and-group-presets"></a> <a id="source-creating-comment-and-group-presets-1"></a> <a id="source-customizing-the-look-of-a-comment-or-group"></a> <a id="source-creating-and-using-presets"></a> <a id="source-configuring-a-default-preset"></a> <a id="source-removing-a-preset"></a> <a id="source-notes"></a>

Custom comment and node-group settings can be stored as presets so you can drop them in again whenever you like. Across a team, presets become a shared set of coloring and naming conventions that keep Script Canvas graphs clearer and more consistent.

### Customizing the Look of a Comment or Group

Before turning an existing node comment or node group into a preset, dial in its color and font through the **Background Color** and **Font Settings** options in **Node Inspector**.

Illustration: Using Script Canvas Node Inspector to customize node comments and node groups. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

Additional detail lives in [Customizing Groups](grouping-nodes/customizing-groups.md).

### Creating and Using Presets

Within the Script Canvas editor you can spin up a preset from any node group or node comment you already have.

**To create a preset from a group or comment**

1. Right-click the group or comment and pick **Create Preset From**. The resulting preset retains the font settings and color of the source group or comment, but not its display text.
Illustration: Creating a preset from an existing comment in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

1. When the **Set Preset Name** dialog box appears, type a name for the preset and click **OK**.
Illustration: Naming a comment or group preset in Script Canvas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

1. To apply the preset you made, right-click the canvas, choose **Add Comment** or **Group**, and then select the preset comment or group you created.
Illustration: Choosing a preset comment ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

### Configuring a Default Preset

Either a node group or a comment can have one preset designated as its default. That default group or comment gets produced whenever you do any of the following:
+ On the Script Canvas editor toolbar, click the new comment Illustration: New comment icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)). or new group Illustration: New group icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)). icon.
+ Press **Ctrl+Alt+M** to create a comment.
+ Press **Ctrl+Shift+G** to create a group.

**To configure a default preset**

1. In the Script Canvas editor, choose **Tools**, **Presets Editor**.

1. For **Construct Type,** choose **Comment** or **Node Group**.

1. Under **Is Default**, pick the preset you want as the default, then click **OK**.
Illustration: Setting a preset as the default in the Script Canvas Presets Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

### Removing a Preset

Deleting presets is handled through the Script Canvas Presets Editor.

**To remove a preset**

1. In the Script Canvas editor, choose **Tools**, **Presets Editor**.

1. For **Construct Type,** choose **Comment** or **Node Group**.

1. Pick the preset you intend to delete.
Illustration: Using the Presets Editor in Script Canvas to remove a comment preset. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-comment-and-group-presets.md)).

1. Click **Remove**, then click **OK**.

### Notes
+ A preset can't be edited once it's set up. Instead, delete it through the **Presets Editor** and build it again.
+ Rebuilding a preset won't push your edits onto any comments or groups that were already created from the previous version.
