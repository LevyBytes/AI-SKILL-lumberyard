# Synchronizing Animation Graphs Example: Using Script on the Primary Graph to Control Shooting, The Example in Action

<a id="source-using-script-on-the-primary-graph-to-control-shooting"></a> <a id="source-the-example-in-action"></a>

The example's Lua script on the primary entity (the robot) catches the keyboard input that toggles the gun's firing. The robot entity's animation graph uses the **Boolean (checkbox)** type for its `shoot` parameter. When the gun fires, `shoot` is true. Since `shoot` is a named Boolean parameter, the primary entity's Lua script reaches for the `SetNamedParameterBool` function on the `AnimGraphComponentBus`.

The complete script demonstrates how the `SetNamedParameterBool` function toggles the shooting status.

```
-- syncGun.lua
local syncGun =
{
}

function syncGun:OnActivate()
    self.ShootControlInputBusId = InputEventNotificationId("ShootControl");
    self.ShootControlInputBus = InputEventNotificationBus.Connect(self, self.ShootControlInputBusId);
	self.Shooting = false;
end

function syncGun:HandleShootControl(floatValue)
	if (floatValue > 0 and self.Shooting == false ) then
		AnimGraphComponentRequestBus.Event.SetNamedParameterBool(self.entityId, "shoot", true);
		self.Shooting = true;
	elseif(floatValue < 0 and self.Shooting == true ) then
		AnimGraphComponentRequestBus.Event.SetNamedParameterBool(self.entityId, "shoot", false);
		self.Shooting = false;
	end
end

function syncGun:HandleInput(floatValue)
	if (InputEventNotificationBus.GetCurrentBusId() == self.ShootControlInputBusId) then
		self:HandleShootControl(floatValue);
	end
end

function syncGun:OnPressed(floatValue)
	self:HandleInput(floatValue);
end

function syncGun:OnHeld(floatValue)
    self:HandleInput(floatValue);
end

return syncGun;
```

### The Example in Action

The animated image below captures the finished example running with sync mode switched off. The robot fires while the gun stays quiet.

`Illustration: Sync mode off ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-example-sync-off.gif)`

The animated image below captures the example with sync mode switched on. Now the gun fires whenever the robot fires.

`Illustration: Sync mode on ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-example-sync-on.gif)`

Prerequisites: [owning Synchronizing Animation Graphs Example context](add-required-components.md).
