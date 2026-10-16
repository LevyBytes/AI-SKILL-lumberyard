# Using Multiple Skin Attachments for an Actor: Using Multiple Skin Attachments for an Actor, Using a Single FBX File, Using Multiple FBX Files

<a id="source-using-multiple-skin-attachments-for-an-actor"></a> <a id="source-using-multiple-skin-attachments-for-an-actor-1"></a> <a id="source-using-a-single-fbx-file"></a> <a id="source-using-multiple-fbx-files"></a>

Multiple skin attachments let you give an actor or character swappable parts like a hat or a belt. The meshes for these extra attachments may live inside one FBX file or be split across several FBX files. As you decide between a single FBX file and multiple ones, weigh the following:

**Topics**
+ [Using a Single FBX File](using-multiple-skin-attachments-for-an-actor.md)
+ [Using Multiple FBX Files](using-multiple-skin-attachments-for-an-actor.md)

**Single FBX file with all skinned attachments (meshes) embedded**
+ Suits an actor that has only a small number of added or active attachments.
+ Slows things down at first with Asset Processor, particularly when meshes are high fidelity. The eventual runtime performance, though, matches that of multiple FBX files.
+ Cuts down on the number of FBX files to track, at the cost of flexibility when modifying assets.

**Multiple FBX files, each embedded with a skin attachment (mesh) that can be applied to an actor.**
+ Several source files to track across a project.
+ Lets several content creators work the meshes however they need.
+ Asset Processor produces an `.mtl` (material) file per FBX whether or not you plan to share materials.

Whichever route you take, single or multiple FBX files, you create one actor for every skinned mesh attachment. Going the single-FBX route calls for a bit of extra setup in the **FBX Settings** tool.

For more information, see [Customize FBX asset export with FBX Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-intro.md).

To grab the assets used in the sections below, see [Amazon Lumberyard Downloads] and pick the Lumberyard characters file.

### Using a Single FBX File

With one FBX file holding several meshes, you must build an actor per attachment. A cowboy character, for example, would be one actor, while his swappable hat and belt each have to be added as further actors.

**To add multiple actors from a single FBX file in the FBX Settings tool**

1. In Lumberyard Editor's **Asset Browser**, right-click the `.fbx` file holding your meshes and choose **Edit Settings**.

1. On the **Actors** tab, click **Add another actor**.

One actor representing your character should be present already. Whatever further actors you add serve as the attachments, such as articles of clothing.

1. For the **Actor** group, type the actor name, such as *cowboy_hat*, and then click the mesh icon to choose the mesh you want as an attachment.

1. Inside the **Select nodes** dialog box, pick the mesh, then click **Select**.

Your **Actor** groups should now resemble the following.
**Example**

1. Click **Update** to store your settings and shut the **FBX Settings** tool.

1. In the **Asset Browser**, browse to the folder holding your FBX file to see your actor files. The primary actor shows up alongside each attachment you added.
**Example**

In the **Asset Browser**, one FBX file carries both the primary actor and the attachments.

### Using Multiple FBX Files

When each skin attachment gets its own FBX file, Asset Processor automatically produces an **Actor** file per FBX file. Touch the **FBX Settings** tool only when you want to override Asset Processor's default behavior.

**Example**
In the **Asset Browser**, several FBX files each hold a distinct actor file.
