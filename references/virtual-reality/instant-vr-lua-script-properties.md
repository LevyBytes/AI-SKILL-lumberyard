# InstantVR Lua Script Properties: InstantVR Lua Script Properties, InstantVR Known Issue

<a id="source-instantvr-lua-script-properties"></a> <a id="source-instantvr-lua-script-properties-1"></a> <a id="source-instantvr-known-issue"></a>

The **instantVR**'s assets are viewable in the **Entity Outliner**. Inside the **instantVR** slice sits a Lua script named `instantVR`, which holds many of the child entities responsible for controller tracking and teleport support.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/virtual-reality-instant-vr-lua.md)

These are the properties the `instantVR` Lua script exposes:

**TeleportInputEventNameRight**
The name of the input event that fires the right controller's teleport.

**ControllerEntityRight**
The name of the right controller entity.

**TeleportUseNavMesh**
When selected, the teleport function validates against the navigation area.
Selecting **TeleportUseNavMesh** but not **TeleportUseTerrain** makes the teleport ray cast lean only on the nav mesh to find the valid area; with no nav mesh found, it paints an 'invalid' indicator onto terrain.
With both selected, teleport validation casts a ray at both the terrain and the navigation mesh. The teleport spot counts as valid only when both beams strike terrain and nav mesh; otherwise it's invalid.

**TeleportEntityInvalid**
The name of the entity that spawns the invalid teleport location entity.

**TeleportEntityValid**
The name of the entity that spawns the valid teleport location entity.

**TeleportInputEventNameLeft**
The name of the input event that fires the left controller's teleport.

**TeleportMaxDistance**
The farthest distance you can teleport.

**CameraEntity**
The name of the camera entity, which sets the transform for the HMD and controllers.

**TeleportUseTerrain**
When selected, the teleport function validates against the terrain.
Selecting **TeleportUseTerrain** but not **TeleportUseNavMesh** makes the teleport ray cast validate against terrain alone, so the teleport stays valid as long as it touches terrain.
With both selected, teleport validation casts a ray at both the terrain and the navigation mesh. The teleport spot counts as valid only when both beams strike terrain and nav mesh; otherwise it's invalid.

**TeleportBeamSpawner**
The name of the teleport beam arc entity that entities spawn along, although it doesn't trace the ray cast line precisely.

To tailor the `instantVR` Lua script, give these tweaks a try:
+ Swap the controllers for a different model by changing the **Static asset** on the **Static Mesh** component.
+ Bump **TeleportMaxDistance** up to a large value.
+ Clear **TeleportUseNavMesh** and scale the walls.
+ Open the **InvalidLocationSpawner** and **ValidLocationSpawner** dynamic slices and swap out the entities they spawn.

### InstantVR Known Issue

Changing the size and position of the navigation area in Lumberyard Editor means you have to rebuild it by hand, clicking **Game**, **AI**, **Generate Triangulation**. The navigation area also rebuilds itself automatically whenever you restart Lumberyard Editor or reload the level.
