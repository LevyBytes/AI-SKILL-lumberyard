# Exporting Actors and Motions: Exporting Actors and Motions, Using the Maya Game Exporter

<a id="source-exporting-actors-and-motions"></a> <a id="source-exporting-actors-and-motions-1"></a> <a id="source-using-the-maya-game-exporter"></a>

Follow the best practices below as you export your skinned meshes through the **FBX Settings** tool.
+ When you work in the z-up world coordinate system, follow these guidelines:
  + Confirm that z is chosen as the up-axis world coordinate system in your DCC scene.
  + As you export an `.fbx` file, set z for the axis conversion up axis.
+ When you work in the y-up world coordinate system, follow these guidelines:
  + Confirm that y is chosen as the up-axis world coordinate system in your DCC scene.
  + As you export an `.fbx` file, set y for the axis conversion up axis.
+ As you create an `.actor` file, export your skinned mesh in the bind pose with no keyframes.
+ As you create a `.motion` file, bake the animations before exporting. You can instead bake them while running your DCC's `.fbx` export tools.
+ Export the skeleton and mesh only. Keep transforms, groups, and parent nodes out of the hierarchy above your root joint. For motion extraction to work properly, the root joint has to sit as the topmost parent of the skeletal hierarchy.
+ Strip out any geometry, bones, vertices, materials, and nodes the `.fbx` asset doesn't need. Trimming these shortens processing time and improves the odds the automatic processing succeeds without later tweaks. Inside your DCC, you might tag nodes with an `_ignore` suffix to keep them from being processed.
+ We suggest enabling either the [EMotion FX Animation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-emotionfx-animation.md) gem or the CryLegacyAnimation gem, but not the two together. The animation gem you aren't using can be turned off. For more information, see [Add modular features and assets with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md).
+ Follow these guidelines for vertex count:
  +

**If you enabled the CryLegacyAnimation gem:**
Asset Processor works through your `.fbx` file to produce an `.actor` file. Now and then, the vertex tally won't line up with the original count from the `.fbx` file. After asset processing, Lumberyard caps skinned geometry at 65,536 vertices. Even so, your DCC tool's original vertex count can't reach 65,536 vertices. A good modeling rule of thumb is to divide 65,536 by 3, giving you 21,845 vertices, which lets you import `.fbx` files holding 21,845 vertices or fewer. Once you export the `.fbx` file, confirm that Asset Processor handled the skinned mesh without trouble. If it didn't, trim the model's vertex count until the file processes cleanly.
  +

**If you enabled the [EMotion FX Animation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-emotionfx-animation.md) gem:**
After processing, the theoretical ceiling on vertices for skinned meshes is 4,294,967,295 (232 – 1). That limit runs extraordinarily high, yet we still suggest sticking to best practices as you model your skinned meshes. Keep your polygon count reasonable and fitting for the game device you're targeting. Play with the polygon count to land the quality you want while still keeping game performance in balance. If your game shows many actors on screen at once, you may have to dial the polygon count back. Polygon counts can run anywhere from 1,000 to 30,000. Which count suits you comes down to the game device along with the actor's performance and quality.
  + The more vertices an `.fbx` file holds, the longer Asset Processor needs to process it. Check Asset Processor frequently and watch for errors.

### Using the Maya Game Exporter

The settings below are the ones the Maya Game Exporter typically uses as you bring your skinned mesh character into Lumberyard.

**Export settings for .actor files**
+ Use the **Model** tab to export your `.fbx` files.
`Illustration: Models tab in the Maya Game Exporter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-fbx-importer-export-actors-motons.md)).(fbx-settings-actors-model-tab.png)`
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Select the **Skinning** check box.
  + If you are exporting blendshapes (morph targets), select the **Blendshapes** check box.
  + Clear the **Animation** check box. If this is selected, a `.motion` file is created.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select the whole skeleton's worth of bones for the character along with all of the skinned meshes.
+ Click **Export**.

**Export settings for .motion files (Animation Clips tab)**
+ Use the **Animation Clips** tab to export your `.fbx` files.
`Illustration: Animation Clips tab in the Maya Game Exporter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-fbx-importer-export-actors-motons.md)).(fbx-settings-motions-animation-clips-tab.png)`
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Click the **+** button to add an animation clip.
  + For **Clip Name**, enter a name for the clip.
  + For **Start** and **End**, specify a frame.
  + Select the **Bake Animation** check box.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select every bone in the character's skeleton.
+ If blendshapes are going out with your animation, also select the skinned mesh carrying the blendshape animations. When a character's face mesh carries blendshapes, for example, pick the skeleton along with that face mesh.
+ Click **Export**.

**Export Settings for .motion files (Time Editor tab)**
+ Use the **Time Editor** tab to export your `.fbx` files.
`Illustration: Time Editor tab in the Maya Game Exporter. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-fbx-importer-export-actors-motons.md)).(fbx-settings-motions-time-editor-tab.png)`
+ Use the following settings:
  + Select **Export Selection** from the drop-down list.
  + Select the clip that you want to export from the **Time Editor Clips** drop-down list.
  + Click the **+** button to add an animation clip.
  + Select the **Bake Animation** check box.
  + Select your world coordinate system from the **Up Axis** drop-down list.
  + Navigate to a save path and specify the name of your `.fbx` file.
+ Once you've settled on these settings, select every bone in the character's skeleton.
+ If blendshapes are going out with your animation, also select the skinned mesh carrying the blendshape animations. Should a character's face mesh hold blendshapes, say, grab both the skeleton and the face mesh together.
+ Click **Export**.
