# Creating Skinned Meshes for Actors

<a id="source-creating-skinned-meshes-for-actors-exporting-actors-and-motions-troubleshooting-skinned-meshes-creating-additive-animations-"></a> <a id="source-overview"></a> <a id="source-creating-skinned-meshes-for-actors"></a> <a id="source-creating-skinned-meshes-for-actors-1"></a> <a id="source-setting-up-the-world-coordinate-system-and-root-joint"></a>

Follow the best practices below as you build your character for the **Animation Editor**. Within Lumberyard, a character amounts to a skinned mesh.

### Setting up the World Coordinate System and Root Joint

When your DCC uses either the y-up or z-up world coordinate system, set up your character along these lines:
+ Give your skinned mesh a root joint. This is required so that motion extraction behaves correctly in the **Animation Editor**.
+ Keep transforms, groups, and parent nodes out of the hierarchy above your root joint. For motion extraction to work properly, the root joint has to sit as the topmost parent of the skeletal hierarchy.
+ Place the root joint's position right at the origin: 0,0,0.
+ Zero out the root joint's rotation and orientation, setting both to 0,0,0.
+ Position your character so its front faces you in the front orthographic camera view.
+ While working in the Lumberyard **Animation Editor**, make sure your imported character points toward the positive y direction. Asset Processor drops a **Coordinate system change** modifier into the `.fbx` settings on its own. For **Facing Direction**, the default is **Rotate 180 degrees around the up axis**, which lines up the game entity's forward direction with the character so both face the same way.
+ Should your character face the negative y direction after import into the **Animation Editor**, head to the **Asset Browser**, right-click your `.fbx` file and choose **Edit Settings**. For the **Coordinate system change** modifier, set **Facing Direction** to **Do Nothing**.
+ Apply the same **Coordinate system change** modifier to the actor and to every one of the actor's motions. This is required so that animations behave correctly in the **Animation Editor**.
