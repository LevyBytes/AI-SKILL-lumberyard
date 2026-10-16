# Probe validation and time parsing



Save as `Scripts/ProbeValidation.lua` in StarterGame. Install the companion modules: [ProbeBlending.lua](probe-blending-component-lifecycle.md), [ProbeSelection.lua](probe-selection-across-midnight.md), [ProbeFade.lua](probe-fade-priorities-and-debug.md). Attach ProbeBlending.lua to the probe-set entity, populate every probe slot and use at least two distinct HHMM names in 0000–2359. Bake cubemaps at their named times first. This modular example preserves the source’s cycle, blend switch and debug controls.

```lua
local function timeValue(name)
    if type(name) ~= "string" then return nil end
    local code = name:match("(%d%d%d%d)$")
    if not code or (#name > 4 and name:sub(-5, -5):match("%d")) then
        return nil
    end
    local hour = tonumber(code:sub(1, 2))
    local minute = tonumber(code:sub(3, 4))
    if hour >= 24 or minute >= 60 then return nil end
    return hour + minute / 60
end

local function validate(probes)
    local data = {}
    -- Reflected EntityId arrays use zero-based indexing; # is their element count.
    for i = 0, #probes - 1 do
        local probe = probes[i]
        if not EntityId.IsValid(probe) then
            Debug.Error(false, "Every probe slot must contain a valid EntityId")
            return nil
        end
        local name = GameEntityContextRequestBus.Broadcast.GetEntityName(probe)
        local time = timeValue(name)
        if not time then
            Debug.Error(false, "Probe names must end in a valid HHMM time")
            return nil
        end
        data[#data + 1] = { Probe = probe, Time = time }
    end
    if #data < 2 then
        Debug.Error(false, "At least two probes are required")
        return nil
    end
    table.sort(data, function(a, b) return a.Time < b.Time end)
    for i = 2, #data do
        if data[i - 1].Time == data[i].Time then
            Debug.Error(false, "Probe times must be distinct")
            return nil
        end
    end
    return data
end

return validate
```
