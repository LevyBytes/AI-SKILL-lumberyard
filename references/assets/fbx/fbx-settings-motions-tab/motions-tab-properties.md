# FBX Settings Motions tab

<a id="source-fbx-settings-motions-tab-fbx-settings-physx-tab"></a> <a id="source-overview"></a> <a id="source-fbx-settings-motions-tab"></a> <a id="source-fbx-settings-motions-tab-1"></a> <a id="source-motions-tab-properties"></a> <a id="source-additive-motion-modifier"></a> <a id="source-comment-modifier"></a>

****

| --- |
| This capability ships as a preview release and may change. |

Animation sequences inside one `.fbx` file can be turned into **Motions**. Every **Motion** yields its own `.motion` file, and the processed runtime assets appear beneath the `.fbx` file in the **Asset Browser**.

**Important**
The animation in your `.fbx` ought to be *baked* — in other words, every animated channel keyed on each frame. Third-party animation tools sometimes rely on functions and simulations to interpolate across keyframes, and those results don't make it out of your `.fbx` unless the animation has been baked down into the channels.

To learn more, refer to [Animation Editor File Types](../../../animation/animation-editor-file-types.md).

**Contents**
+ [Motions tab properties](motions-tab-properties.md)
+ [Additive motion modifier](motions-tab-properties.md)
+ [Comment modifier](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-settings-motions-tab.md#w31aac11b9c11c15c17)
+ [Compression Settings modifier](compression-settings-modifier.md)
+ [Coordinate system change modifier](compression-settings-modifier.md)
+ [Motion range modifier](compression-settings-modifier.md)
+ [Scale motion modifier](compression-settings-modifier.md)

### Motions tab properties

![The FBX Settings Motions tab.]

****Add another motion****
Adds an animation to be exported as a `.motion` from the `.fbx` file.

****Name motion****
Type a label for the motion. This becomes the name of the `.motion` file that appears beneath the `.fbx` file in the **Asset Browse**.

****Select root bone****
Choose the root bone of the animated skeleton's hierarchy. By default, the skeleton's topmost parent bone serves as the root bone.

****Add Modifier****
Modifiers expose extra, specialized processing controls. Click the **Add Modifier** button to bring up the modifiers you can choose from:
+ **Additive motion**
+ **Comment**
+ **Compression settings**
+ **Coordinate system change**
+ **Motion range**
+ **Scale motion**

### Additive motion modifier

![The FBX Settings Motion tab Additive motion modifier.]

Exports the animation as an additive motion. Such motions can be stacked over base motions while leaving the base motion's behavior intact.

****Base Frame****
Identifies the frame number holding the reference pose.

For more information, see

### Comment modifier

![The FBX Settings Motion tab Comment modifier.]

Attach a note to the file. For instance, you might record what changed in the `.fbx` for tracking, or jot down export-option reminders. Notes have no bearing on how the file gets processed, and a mesh group can carry several comment modifiers.
