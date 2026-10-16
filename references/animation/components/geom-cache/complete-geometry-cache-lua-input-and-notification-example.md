# Geom Cache: Complete geometry-cache Lua input and notification example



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


Prerequisites: [owning Geom Cache context](parameters.md).
