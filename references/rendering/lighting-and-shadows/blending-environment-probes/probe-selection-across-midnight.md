# Probe selection across midnight



Save as `Scripts/ProbeSelection.lua` in StarterGame. Install the companion modules: [ProbeBlending.lua](probe-blending-component-lifecycle.md), [ProbeValidation.lua](probe-validation-and-time-parsing.md), [ProbeFade.lua](probe-fade-priorities-and-debug.md). Attach ProbeBlending.lua to the probe-set entity, populate every probe slot and use at least two distinct HHMM names in 0000–2359. Bake cubemaps at their named times first. This modular example preserves the source’s cycle, blend switch and debug controls.

```lua
local function selectPair(data, currentTime)
    -- data is validated, sorted and contains at least two distinct times in [0, 24).
    currentTime = currentTime % 24
    local a, b = #data, 1
    for i = 1, #data do
        if currentTime < data[i].Time then
            b = i
            a = i == 1 and #data or i - 1
            break
        end
    end
    local duration = (data[b].Time - data[a].Time) % 24
    local elapsed = (currentTime - data[a].Time) % 24
    return a, b, elapsed / duration
end

return selectPair
```
