# Synchronizing Animation Graphs Example: Using a Script on the Secondary Graph to Toggle Synchronization

<a id="source-using-a-script-on-the-secondary-graph-to-toggle-synchronization"></a>

Lua Script components ride on both the primary (robot) and secondary (gun) entities in this example. The primary entity's script governs the firing of the gun, while the secondary entity's script governs the sync mode. Adding a Lua script to an entity means attaching a [Lua Script component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lua-scripting-intro-add-script-to-component.md) to the entity and then binding the script to that component.

The gun entity's Lua script takes in the keyboard input that toggles the sync mode. To bring the secondary graph into sync with the primary graph, the script calls on the `SyncAnimGraph` EBus event. In the example below, `self.entityId` points to the secondary entity (the gun), while `self.Properties.PrimaryEntity` points to the robot.

```
AnimGraphComponentRequestBus.Event.SyncAnimGraph(self.entityId,self.Properties.PrimaryEntity);
```

To break the secondary graph's sync with the primary graph, that same script calls on the `DesyncAnimGraph` EBus event.

```
AnimGraphComponentRequestBus.Event.DesyncAnimGraph(self.entityId,self.Properties.PrimaryEntity);
```

The complete script demonstrates how the `SyncAnimGraph` and `DesyncAnimGraph` methods respond to the `SyncControl` input event.

```
-- syncSample.lua
local syncSample =
{
	Properties =
    {
		PrimaryEntity = { default = EntityId() }
	},
}

function syncSample:OnActivate()
    self.SyncControlInputBusId = InputEventNotificationId("SyncControl");
    self.SyncControlInputBus = InputEventNotificationBus.Connect(self, self.SyncControlInputBusId);
    self.ShootControlInputBusId = InputEventNotificationId("ShootControl");
    self.ShootControlInputBus = InputEventNotificationBus.Connect(self, self.ShootControlInputBusId);
	self.SyncControl = false;
	self.Shooting = false;
end

function syncSample:HandleSyncControl(floatValue)
	if (floatValue > 0 and self.SyncControl == false ) then
		AnimGraphComponentRequestBus.Event.SyncAnimGraph(self.entityId, self.Properties.PrimaryEntity);
		self.SyncControl = true;
	elseif(floatValue < 0 and self.SyncControl == true ) then
		AnimGraphComponentRequestBus.Event.DesyncAnimGraph(self.entityId, self.Properties.PrimaryEntity);
		self.SyncControl = false;
	end
end

function syncSample:HandleInput(floatValue)
	if (InputEventNotificationBus.GetCurrentBusId() == self.SyncControlInputBusId) then
		self:HandleSyncControl(floatValue);
	end
end

function syncSample:OnPressed(floatValue)
	self:HandleInput(floatValue);
end

function syncSample:OnHeld(floatValue)
    self:HandleInput(floatValue);
end

return syncSample;
```


Prerequisites: [owning Synchronizing Animation Graphs Example context](add-required-components.md).
