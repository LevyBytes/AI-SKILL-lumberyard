# Blending Environment Probes: RoomLights.lua complete example



```
local RoomLights =
{
    -- Defines properties that are exposed in the Entity Inspector window
    Properties =
    {
        Speed = 1.0,              -- Use to modify the speed of the light cycle
        LightEntity = EntityId(), -- Set this to a Light component that will have its intensity changed
        ProbeEntity = EntityId(), -- Set this to an Environment Probe component that will be faded out in sync with the Light component
    }
}
 
function RoomLights:OnActivate()
    -- Subscribes to per-frame tick updates
    self.tickBusHandler = TickBus.Connect(self);
     
    -- Tracks the total number of seconds that the script has been running
    self.time = 0;
     
    -- The level at which the light starts is its max value. Light level is
    -- reduced periodically to dim the light, and then raised back to its max level.
    self.maxLightLevel = Light.Event.GetDiffuseMultiplier(self.Properties.LightEntity);
end
 
function RoomLights:OnDeactivate()
    self.tickBusHandler:Disconnect();
     
    -- Restores entities to their default settings
    Light.Event.SetDiffuseMultiplier(self.Properties.LightEntity, self.maxLightLevel);
    Light.Event.SetProbeFade(self.Properties.ProbeEntity, 1);
end
 
function RoomLights:OnTick(deltaTime, timePoint)
    self.time = self.time + deltaTime;
     
    -- Increases and decreases brightness between 0 and 1 as time passes
    local brightness = Math.LerpInverse(-1, 1, Math.Sin(self.time * self.Properties.Speed));
     
    -- Sets the brightness of the light
    Light.Event.SetDiffuseMultiplier(self.Properties.LightEntity, brightness * self.maxLightLevel);
 
    -- Sets the fade value of the probe
    Light.Event.SetProbeFade(self.Properties.ProbeEntity, brightness);
     
end
 
return RoomLights
```



Prerequisites: [owning Blending Environment Probes context](overview.md).
