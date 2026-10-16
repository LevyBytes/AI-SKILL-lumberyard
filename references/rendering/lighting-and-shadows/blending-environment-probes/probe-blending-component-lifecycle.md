# Probe blending component and lifecycle



Save as `Scripts/ProbeBlending.lua` in StarterGame. Install the companion modules: [ProbeValidation.lua](probe-validation-and-time-parsing.md), [ProbeSelection.lua](probe-selection-across-midnight.md), [ProbeFade.lua](probe-fade-priorities-and-debug.md). Attach ProbeBlending.lua to the probe-set entity, populate every probe slot and use at least two distinct HHMM names in 0000–2359. Bake cubemaps at their named times first. This modular example preserves the source’s cycle, blend switch and debug controls.

```lua
local validate = require("Scripts.ProbeValidation")
local selectPair = require("Scripts.ProbeSelection")
local applyBlend = require("Scripts.ProbeFade")

local ProbeBlending = {
    Properties = {
        Probes = { default = { EntityId(), EntityId() } },
        ShowDebugOutput = false,
        Blend = true,
        UseToD = true,
        CycleTime = 10
    }
}

function ProbeBlending:OnActivate()
    self.time = 0
    self.ProbeData = nil
    if not self.Properties.UseToD and self.Properties.CycleTime <= 0 then
        Debug.Error(false, "CycleTime must be > 0")
        return
    end
    self.ProbeData = validate(self.Properties.Probes)
    if self.ProbeData then
        self.tickBusHandler = TickBus.Connect(self)
    end
end

function ProbeBlending:OnDeactivate()
    if self.tickBusHandler then
        self.tickBusHandler:Disconnect()
        self.tickBusHandler = nil
    end
end

function ProbeBlending:OnTick(deltaTime, timePoint)
    if not self.ProbeData then return end
    local currentTime
    if self.Properties.UseToD then
        currentTime = StarterGameTimeOfDayUtility.GetTimeOfDay()
    else
        self.time = self.time + deltaTime / self.Properties.CycleTime
        currentTime = (self.time % 1) * 24
    end
    local a, b, blend = selectPair(self.ProbeData, currentTime)
    applyBlend(self.ProbeData, a, b, blend,
        self.Properties.Blend, self.Properties.ShowDebugOutput)
end

return ProbeBlending
```
