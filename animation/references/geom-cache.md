# Geom Cache, Lens Flare

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Geom Cache; Lens Flare.

## Geom Cache

### Geom Cache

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

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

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

### GeometryCacheComponentNotifications Interface

Reacting to events that occur within the **Geometry Cache** component goes through this EBus.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**GeometryCacheComponentNotifications**

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnPlaybackStart | Fires the moment geometry cache playback begins. | None | None | Yes |
| OnPlaybackPause | Fires the moment geometry cache playback is suspended. | None | None | Yes |
| OnPlaybackStop | Fires the moment geometry cache playback halts. | None | None | Yes |
| OnStandinChanged | Fires whenever the geometry cache switches which stand-in is active. This **does** fire when a stand-in switches off and the Geometry Cache turns active in its place. The parameter carries which StandinType the Geometry Cache has switched to. | StandinType | None | Yes |

A sample notification bus script appears below.

```
function example:OnActivate()
    self.geometryCacheNotificationHandler = GeomCacheComponentNotificationBus.Connect(self, self.entityId);
end

function example:OnPlaybackStart()
    Debug.Log("Playback Started");
end

function example:OnDeactivate()
    self.geometryCacheNotificationHandler:Disconnect();
end
```

A fuller sample script demonstrating how to drive the geometry cache from Lua appears below. Read the inline comments to follow what the script does at each point.

```
--Load helpers for handling input events from Lua.
local inputMultiHandler = require('Scripts.Utils.Components.InputUtils')

local geomcachetest =
{
    Properties =
    {
        --Specify an existing entity to swap with an existing stand-in
        replacementStandin = {default = EntityId()}
    },
}

function geomcachetest:OnActivate()
    --Subscribe to geometry cache notifications on this entity
    self.geometryCacheNotificationHandler = GeomCacheComponentNotificationBus.Connect(self, self.entityId);

--Subscribe to some input events
    --Here it is assumed that 4 events are hooked up to input
    self.inputHandlers = inputMultiHandler.ConnectMultiHandlers{
        [InputEventNotificationId("PlayAnimation")] = {
            OnPressed = function(floatValue) self:PlayAnimation(floatValue) end,
        },
        [InputEventNotificationId("PauseAnimation")] = {
            OnPressed = function(floatValue) self:PauseAnimation(floatValue) end,
        },
        [InputEventNotificationId("StopAnimation")] = {
            OnPressed = function(floatValue) self:StopAnimation(floatValue) end,
        },
        [InputEventNotificationId("ChangeStandin")] = {
            OnPressed = function(floatValue) self:ChangeStandin(floatValue) end,
        },
    }

--An identifier for the stand-in that is currently in use
    --0 indicates no stand-in. See :OnStandinChanged
    self.currentStandin = 0;
end

function geomcachetest:OnDeactivate()
    self.geometryCacheNotificationHandler:Disconnect();
end

--These events trigger when input is selected
--The first three are simple playback controls. Last one swaps out the stand-in mesh
function geomcachetest:PlayAnimation(value)
     GeometryCacheComponentRequestBus.Event.Play(self.entityId);
end
function geomcachetest:PauseAnimation(value)
     GeometryCacheComponentRequestBus.Event.Pause(self.entityId);
end
function geomcachetest:StopAnimation(value)
     GeometryCacheComponentRequestBus.Event.Stop(self.entityId);
end

function geomcachetest:ChangeStandin(value)
     GeometryCacheComponentRequestBus.Event.SetStandIn(self.entityId, self.Properties.replacementStandin);
end

--These are the geometry cache notifications
--Emits a simple debug log when events happen

function geomcachetest:OnPlaybackStart()
    Debug.Log("GeometryCache: Playback Started");
end

function geomcachetest:OnPlaybackPause()
    Debug.Log("GeometryCache: Playback Paused");
end

function geomcachetest:OnPlaybackStop()
    Debug.Log("GeometryCache: Playback Stopped");
end

function geomcachetest:OnStandinChanged(standinType)
    Debug.Log(string.format("GeometryCache: Changed standin from %d to %d", self.currentStandin, standinType));
    self.currentStandin = standinType;
end

return geomcachetest
```

## Lens Flare

### Lens Flare

Placing a lens flare onto an entity is what the **Lens Flare** component is for.

### Lens Flare Component Properties

These are the properties exposed by the **Lens Flare** component:

**Visible**
When checked, the lens flare is shown.

**Library**
Pick a lens flare library created in the **Lens Flare** editor.

**Lens flare**
Choose one of the flares offered by the selected lens flare library.Flare Settings

**Minimum spec**
The lowest spec level at which this lens flare turns on.
Default: Low

**FOV**
Degrees of field of view (FOV) surrounding the lens flare. Set this to **360** degrees so the flare can be seen from every angle.
Default: 360

**Size**
How large the lens flare is.

**Attach to sun**
When checked, ties the lens flare to the sun rather than to the entity.

**Ignore vis areas**
When checked, the lens flare disregards vis areas.

**Indoor only**
When checked, the lens flare draws only when indoors.

**On initially**
When checked, the lens flare is already lit at scene start.

**View distance multiplier**
Tune the farthest view distance. As an example, **1.0** keeps the default while **1.1** extends it by 10% past the default.Color Settings

**Tint**
The lens flare's color.

**Tint [alpha]**
An alpha channel value controlling how transparent the flare is.

**Brightness**
How bright the lens flare is.Animation

**Sync with light**
When checked, borrows the animation settings from the supplied light. Pick the light entity using the **Light** setting.

**Light**
Shown once **Sync with light** is enabled. With the picker (the hand icon), choose the light component whose animation settings you want to match.

**Style**
The light animation curve ID (style) matching the values found in `Light.cfx`.

**Speed**
A factor multiplied against the base animation rate.

**Phase**
Where the animation begins, from **0** to **1**. A value of **0.1** starts 10% into the animation.

### EBus Request Bus Interface

To talk to the other components in your game, call the request function below over the EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).
+ **SetLensFlareState** (`On` or `Off`) – Switches the lens flare on or off.
+ **TurnOnLensFlare** – Switches the lens flare on.
+ **TurnOffLensFlare** – Switches the lens flare off.
+ **ToggleLensFlare** – Flips the lens flare state (`on` to `off`, or `off` to `on`).

### EBus Notification Bus Interface

To talk to the other components in your game, use the notification functions below over the EBus interface.

To read more about the Event Bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).
+ **LensFlareTurnedOn** – Emits a signal once the lens flare turns on.
+ **LensFlareTurnedOff** – Emits a signal once the lens flare turns off.

What follows is a sample script that uses the **Request Bus Interface**.

```
function example:OnActivate()
    LensFlareComponentRequestBus.Event.SetLensFlareState(self.entityId, LensFlareComponentState.Off)
    LensFlareComponentRequestBus.Event.TurnOnLensFlare(self.entityId)
    LensFlareComponentRequestBus.Event.TurnOffLensFlare(self.entityId)
    LensFlareComponentRequestBus.Event.ToggleLensFlare(self.entityId)
end
```
