# Probe fade priorities and debug output



Save as `Scripts/ProbeFade.lua` in StarterGame. Install the companion modules: [ProbeBlending.lua](probe-blending-component-lifecycle.md), [ProbeValidation.lua](probe-validation-and-time-parsing.md), [ProbeSelection.lua](probe-selection-across-midnight.md). Attach ProbeBlending.lua to the probe-set entity, populate every probe slot and use at least two distinct HHMM names in 0000–2359. Bake cubemaps at their named times first. This modular example preserves the source’s cycle, blend switch and debug controls.

```lua
local function applyBlend(data, a, b, blend, enabled, debugOutput)
    for i = 1, #data do
        Light.Event.SetProbeFade(data[i].Probe, 0)
    end
    local probeA, probeB = data[a].Probe, data[b].Probe
    if enabled then
        local priorityA = Light.Event.GetProbeSortPriority(probeA)
        local priorityB = Light.Event.GetProbeSortPriority(probeB)
        if priorityA == priorityB then
            -- Pick a distinct unsigned priority without overflow or underflow.
            priorityB = priorityA == 0 and 1 or priorityA - 1
            Light.Event.SetProbeSortPriority(probeB, priorityB)
        end
        if priorityA > priorityB then
            Light.Event.SetProbeFade(probeA, 1 - blend)
            Light.Event.SetProbeFade(probeB, 1)
        else
            Light.Event.SetProbeFade(probeA, 1)
            Light.Event.SetProbeFade(probeB, blend)
        end
    else
        Light.Event.SetProbeFade(probeA, 1)
        Light.Event.SetProbeFade(probeB, 0)
    end
    if debugOutput then
        local output = "Fades> "
        for i = 1, #data do
            local probe = data[i].Probe
            local name = GameEntityContextRequestBus.Broadcast.GetEntityName(probe)
            output = output .. string.format("%s: %.2f | ", name,
                Light.Event.GetProbeFade(probe))
        end
        Debug.Log(output)
    end
end

return applyBlend
```
