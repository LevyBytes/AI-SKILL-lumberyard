# Geom Cache: Geom Cache, Lens Flare, Overview, Geom Cache, Geom Cache Parameters, GeometryCacheComponentRequests Interface

<a id="source-geom-cache-lens-flare"></a> <a id="source-overview"></a> <a id="source-geom-cache"></a> <a id="source-geom-cache-1"></a> <a id="source-geom-cache-parameters"></a> <a id="source-geometrycachecomponentrequests-interface"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Rendering mesh data and playing vertex-based animations out of [Alembic] files is the job of the **Geometry Cache** component. That capability lets you pull off intricate geometry effects that would otherwise be out of reach.

![Example of a Geom Cache component.]

### Geom Cache Parameters

Tailor your geometry cache with the parameters below.

**Geom Cache Parameters**

| Parameter | Description |
| --- | --- |
| Cast Shadows | While selected, shadows are cast by the geometry cache. |
| Visible | While selected, the geometry cache shows up. |
| Use Vis Areas | While selected, vis areas and portals can hide the geometry cache. |
| Play on Start | While selected, the geometry cache animation runs in the editor and starts once the component initializes. |
| Loop | While selected, the geometry cache animation repeats without end. |
| View Distance Multiplier | The Max View Distance parameter gets multiplied by this value to arrive at the actual farthest viewing distance. |
| LOD Distance Ratio | This governs the way LODs get picked. A lower value means less detailed LODs kick in at nearer view distances. |
| Start Time | How many seconds into the animation the component begins playback. As an example, 0.0 starts at the very beginning. 1.0 starts 1 second into the animation. |
| Min Spec | The lowest engine spec at which this Geometry Cache draws. Pick Low to draw at every spec. |
| Max View Distance | The farthest distance from which this geometry cache stays visible. This value gets multiplied by the View Distance Multiplier to arrive at the actual farthest view distance. |
| Geometry Cache Asset | The geometry cache asset that gets rendered. |
| Stand-in | The entity drawn in place of the geometry cache whenever the current camera sits farther off than the Stand-in Distance. That entity must carry a mesh component. |
| Last Frame Stand-in | The entity drawn in place of the geometry cache whenever the animation rests on its last frame. That entity must carry a mesh component. |
| First Frame Stand-in | The entity drawn in place of the geometry cache whenever the animation rests on its first frame. That entity must carry a mesh component. |
| Stand-in Distance | Sets how far the current camera has to sit from the geometry cache's center before the Stand-in takes over. |
| Stream In Distance | Sets how near the camera must come for the geometry cache to begin streaming in animation data to get ready for animation. |
| Material Override | A replacement material applied in place of the one the geometry cache asset supplies. |

### GeometryCacheComponentRequests Interface

Communicating with an entity that carries a **Geometry Cache** component goes through this EBus. It is reachable at runtime and at edit time, from C++, Lua, and ScriptCanvas. Certain functionality may be limited to C++ alone.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**GeometryCacheComponentRequests**

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Play | Starts the geometry cache's animation. When it is already running, the call has no effect. From this point Pause can suspend it or Stop can halt it. | None | None | Yes |
| Pause | Suspends the geometry cache's animation. From this point calling Play resumes it. | None | None | Yes |
| Stop | Halts the geometry cache's animation. The animation returns to the First Frame, where the First Frame Stand-in is available. From this point Play restarts it. | None | None | Yes |
| GetTimeRemaining | Reports how much time is left in the animation. When the animation is paused or stopped, this gives back -1.0. | None | float | Yes |
| GetCurrentStandinType | Reports which `Stand-in` is showing at the moment. Keep in mind that Lua and Script Canvas hand this back as a number rather than as the Enum that C++ uses. 0: No Stand-in 1: `First Frame` stand-in 2: `Last Frame` stand-in 3: `Distance-based` stand-in | None | Stand-in type | Yes |
| SetGeomCacheAsset | Assigns the supplied geometry cache asset. This also serves to switch which geometry cache renders on the fly. | AZ::Data::AssetId | None | No |
| GetGeomCacheAsset | Retrieves whichever geometry cache asset is active. When none is active, it hands back an invalid asset. | None | AZ::Data::Asset<AZ::Data::AssetData> | No |
| SetVisible | Sets whether the geometry cache gets processed for rendering. Switching visibility off also switches off every stand-in tied to this geometry cache. | bool | None | Yes |
| GetVisible | Reports whether the geometry cache gets processed for rendering. Switching visibility off also switches off every stand-in tied to this geometry cache. Note that a true result doesn't mean the geometry cache is on screen at the moment, only that the rendering engine will process it. The geometry cache may still be off screen and not currently visible. | None | bool | Yes |
| SetLoop | Sets whether the geometry cache animation repeats. As long as this stays true, the Last Frame Stand-in never appears. | bool | None | Yes |
| GetLoop | Reports whether the geometry cache animation is configured to repeat. | None | bool | Yes |
| SetStartTime | Sets the point in time, in seconds, where the geometry cache animation should begin. Altering the start time restarts the animation. | float | None | Yes |
| GetStartTime | Reports, in seconds, the start time point currently set on the geometry cache animation. | None | float | Yes |
| SetStreamInDistance | Sets the distance threshold governing geometry cache streaming. Once the gap between the geometry cache's center and the current camera exceeds this value, the geometry cache's animation begins streaming into memory. | float | None | Yes |
| GetStreamInDistance | Reports the distance threshold that governs when the geometry cache streams to memory. | None | float | Yes |
| SetFirstFrameStandIn | Assigns the entity that serves as the `First Frame Stand-in`. The entity id is presumed to reference an entity carrying a mesh component. Visibility of the stand-in is driven by the mesh component's visibility parameter. From the editor interface, picking a first frame stand-in will, on its own, parent the fresh stand-in while releasing the previous one; the bus calls skip that behavior. Invalid entity ids get skipped. This stand-in stays in use until the geometry cache animation begins playing. | AZ::EntityId | None | Yes |
| GetFirstFrameStandIn | Retrieves the entity serving as the First Frame Stand-in. | None | AZ::EntityId | Yes |
| SetLastFrameStandIn | Assigns the entity that serves as the `Last Frame Stand-in`. The entity id is presumed to reference an entity carrying a mesh component. Visibility of the stand-in is driven by the mesh component's visibility parameter. From the editor interface, picking a last frame stand-in will, by itself, parent the fresh stand-in and let go of the previous one; the bus calls leave that behavior out. Invalid entity ids get skipped. As long as the `Loop` parameter stays true, this entity is never shown. This stand-in waits until the geometry cache animation finishes before it is used. | AZ::EntityId | None | Yes |
| GetLastFrameStandIn | Retrieves the entity serving as the Last Frame Stand-in. | None | AZ::EntityId | Yes |
| SetStandIn | Assigns the entity that serves as the distance-based stand-in. The entity id is presumed to reference an entity carrying a mesh component. Visibility of the stand-in is driven by the mesh component's visibility parameter. From the editor interface, choosing a stand-in automatically takes the fresh stand-in as a child and frees the previous one; the bus calls omit that behavior. Invalid entity ids get skipped. This Stand-in stays in use for as long as the gap between the geometry cache's center and the current camera's position exceeds the `Stand-in Distance` parameter. | AZ::EntityId | None | Yes |
| GetStandIn | Retrieves the entity serving as the distance-based Stand-in. | None | AZ::EntityId | Yes |
| SetStandInDistance | Sets the distance threshold governing the stand-in's visibility. | float | None | Yes |
| GetStandInDistance | Reports the distance threshold governing the stand-in's visibility. | None | float | Yes |
