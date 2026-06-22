# Blending Environment Probes, Working With Database Libraries, Font Features

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Blending Environment Probes; Working with Database Libraries; Font Features.

## Blending Environment Probes

### Blending Environment Probes

An **[Environment Probe](component-environment-probe.md)** component lets you dial in the visual quality a space calls for. Environment probes feed into the right reflections, ambient diffuse values, particle diffuse values, and shadow colors.

Every environment probe in a scene captures ambient lighting data. That probe data stays fixed even as other lights in the scene shift position or brightness. The result can look unnatural — picture the sun setting while objects remain brightly lit by a daytime-lighting probe.

For lighting transitions that read convincingly:
+ Build several environment probes, each standing in for a different lighting condition.
+ Write a script that blends them and keeps them in step with the scene's dynamic lights.

As the sun travels from noon toward dusk, for instance, a script gradually crossfades the brighter environment probes into darker ones. A believable full day-to-night cycle might call for eight or more probes.

Environment probes carry a **Probe Fade** property that fades the probe out. You can drive the **Probe Fade** property from Script Canvas, Lua, and the Track View. The property accepts a value from `0.0` to `1.0` standing for a percentage of ambient lighting. Take two overlapping environment probes: ordinarily the higher-priority probe (Probe A) masks the lower-priority one (Probe B), and only Probe A lights objects there. But drop Probe A's **Probe Fade** to **0.5**, and Probe A supplies half the ambient lighting while Probe B supplies the rest.

For how to add an environment probe to a scene, see [Working with Components](component-working.md) and [Environment Probe](component-environment-probe.md). Step-by-step instructions are also available at [Lighting the Environment] in the *Amazon Lumberyard Getting Started Guide*.

**Topics**
+ [Dimmer and Night Light Example](#level-environment-probe-nightlight)
+ [Day to Night Cycle Example](#level-environment-probe-daynight)

### Dimmer and Night Light Example

The scenario below shows how to dim a lamp. A room holds a dimmer lamp and a night light. As the lamp fades, the ambient lighting from the environment probes has to fade in step. The room never goes fully dark, thanks to the night light.

![[Example dimmer and night light scene with Environment Probe components.]]

**To set up the lights, environment probes, and script**

1. In Lumberyard Editor, do the following:

1.  [Create an entity](creating-entity.md) named **lamp**.

1. Add the **[Point Light](component-point-light.md)** component to the entity.

1.  For a high brightness, set these property values:
      + **Cast shadow spec**: `Low`
      + **Diffuse multiplier**: **4**
      + **Max Distance**: **10**

1. Create another entity named **nightlight** and do the following:

1. Add the **[Point Light](component-point-light.md)** component to the entity.

1.  For a low brightness, set these property values:
      + **Cast shadow spec**: `Low`
      + **Diffuse multiplier**: **1**
      + **Max Distance**: **10**

1. Create two [environment probes](component-environment-probe.md). Place them at one location and give them the same size. Name one **probe_light** and the other **probe_dark**.

1. For **probe_light**, set the [**Sort Priority**](component-environment-probe.md#component-environment-probe-settings) property to **1**. This is the probe that fades in and out.

1. For **probe_dark**, leave [**Sort Priority**](component-environment-probe.md#component-environment-probe-settings) at its default. It should read **0**.

1. The next step has you bake the **probe_light** entity. Baking means storing the environment probe's lighting information.

To bake the **probe_light**, do the following:

1. Select the **probe_light** entity.

1. In the **Entity Inspector**, under [**Cubemap generation**](component-environment-probe.md#component-environment-probe-cubemap), click **Generate**.

Once the cubemap is generated, the **Generate** button gives way to an **Add Bounce** button.

1. Click **Add Bounce** to rebake the probe with bounced light.

1. [Hide](component-entity-outliner-entities.md#component-entity-outliner-hiding) the **probe_light** entity. That keeps the **probe_light** entity's lighting from baking into the **probe_dark** entity.

1. To bake the **probe_dark** entity, do the following:

1. Select and [hide](component-entity-outliner-entities.md#component-entity-outliner-hiding) the **lamp** entity. That keeps the **lamp** entity's light from baking into the **probe_dark** entity.

1. Select the **probe_dark** entity.

1. In the **Entity Inspector**, under [**Cubemap generation**](component-environment-probe.md#component-environment-probe-cubemap), click **Generate**.

Once the cubemap is generated, the **Generate** button gives way to an **Add Bounce** button.

1. Click **Add Bounce** to rebake the probe with bounced light.

1. [Show (unhide)](component-entity-outliner-entities.md#component-entity-outliner-hiding) the **probe_light** and **lamp** entities.

1. Create an entity and do the following:

1. Add the **[Lua Script](component-lua-script.md)** component to the entity.

1. In the **Lua Script** component, for the **Script** property, click the (**...**) icon, then browse to and select the `RoomLights.lua` file. See [`RoomLights.lua`](#room-light-example-script).
**Note**
To make the script file, paste the code into a text file. Change its extension to `.lua` and save it in your project directory.

1. In the **Lua Script** component, for the **LightEntity** property, click the target icon ![[Target picker icon]] and pick the **lamp** entity in the viewport. The **Entity Outliner** also works for selecting the **lamp** entity.

The **lamp** entity appears in the **LightEntity** box.

1. In the **Lua Script** component, for the **ProbeEntity** property, click the target icon ![[Target picker icon]] and pick the **probe_light** entity in the viewport.

The **Entity Outliner** also works for selecting the **probe_light** entity.

The **Lua Script** component should resemble this example:
![[Lua Script component has LightEntity set to lamp, and ProbeEntity set to probe_light.]]

**Example**
Here is the `RoomLights.lua` script.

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

```
function RoomLights:OnDeactivate()
    self.tickBusHandler:Disconnect();

-- Restores entities to their default settings
    Light.Event.SetDiffuseMultiplier(self.Properties.LightEntity, self.maxLightLevel);
    Light.Event.SetProbeAttenuation(self.Properties.ProbeEntity, 1);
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

### Day to Night Cycle Example

Here is a richer, frequently-built scenario for producing a complete day-to-night cycle. It borrows the same idea as the dimmer covered in the Dimmer and Night Light Example, except that rather than dialing the bulb's intensity up and down, you move the sun across the sky. Pulling that off calls for many probes blended together, and dawn and dusk each need a denser cluster of probes than noon or midnight do. Work through the procedure and script outline below to begin.

**Setting up the probes and script for a day-to-night cycle**

1. Build a group of entities that stand in for times, placing them all at one spot and sizing them identically.

1. Give each entity a name matching a point on the 24-hour clock — for instance, **probe1200** for noon.

For example, start with 0000, 0550, 0600, 0610, 1200, 1750, 1800, and 1810. A probe at 2400 is unnecessary since it coincides with 0000. As you'll see, the probes bunch up more tightly around dawn and dusk than they do at noon and midnight.
**Note**
The names you pick for these probes are up to you, provided each one finishes with the 4-digit time designation. Later in this procedure the script scans for entities whose names end in four digits that map to a time.

1. Add an **Environment Probe** component to each entity.

1. Conceal the probes, keeping each one's output out of the others' baked lighting.

1. Bake every probe by working through these steps:

1. Pick one environment probe. There's no need to reveal (unhide) it before baking.

1. Open the **Time Of Day** editor.

1. Set the **Current Time** to the value matching that probe's name, then close the **Time of Day** editor.

1. Keeping the probe selected, click **Generate** to produce the cubemap.

1. (Optional) For extra simulated light bounces, reveal (unhide) the environment probe and click **Add Bounce**.

1. If it isn't hidden already, hide the probe and then run through these steps again for the next probe.

1. Once every probe has had its time of day set and its cubemap baked, make one more entity and call it **probe_set**.

1. Select the probes and move them into the **probe_set** entity.
![[Move all the environment probes into the parent entity, probe_set.]]

1. In the **Entity Outliner**, do the following:

1. Select the **probe_set** entity.

1. Add the **Lua Script** component to the entity.

1. On the **Lua Script** component, find the **Script** property, click (**...**), then browse to and pick the `ProbeBlending.lua` file. See `ProbeBlending.lua`.
**Note**
To make the script file, paste the code into a plain text file. Change its extension to `.lua` and save it inside your project directory.

1. Still on the **Lua Script** component, under **Probes**, click **+** repeatedly until the count of **EntityId** slots matches how many probes you have.
![[Create EntityID slots to match the number of environment probes in the Lua Script component.]]

1. Point every probe at a single **EntityId** probe slot belonging to the script. Within the **Entity Inspector**, click the target icon ![[Target picker icon]] beside an empty slot, then choose a probe in the **Entity Outliner**. Keep going until every slot has been filled.

The following example shows all the empty slots now populated. Until a probe is chosen, each **EntityId** box stays empty.
![[Lua Script component with all probes selected.]]

**Example**
The `ProbeBlending.lua` script follows. Using it requires that you be working in the StarterGame project.

```
-- This script connects a set of probes to the time-of-day cycle and blends between them as time progresses.
-- It supports an arbitrary number of probes. This means that you can use as many or as few as you need.
-- A minimum of two environment probes are required. You likely need more to get convincing results, particularly around dawn and
-- dusk when lighting conditions change dramatically.

-- This script is provided as an example to help you get started. It is not an official feature, and is
-- therefore not guaranteed to address every need or be completely free from defects.

local ProbeBlending =
{
    Properties =
    {
        Probes = { default = { EntityId(),EntityId() } }, -- Each probe entity's name must end in a 24-hour time code such as "envProbe1830" for a probe at 6:30pm
        ShowDebugOutput = false, -- If true, on every frame the script dumps the blend values for all probes to the console output
        Blend = true,   -- If false, pops between probes rather than blending between them (mostly for demonstration purposes)
        UseToD = true,  -- If true, progression is based on Time of Day (ToD). If false, an internal timer. Turning this off can be useful for testing purposes.
        CycleTime = 10  -- If UseToD = false, this is the number of seconds in one full cycle
    },

`MAX_TIME` = 24.0,
    ProbeData = {} -- Will be filled with entries {Probe=, Time=) sorted by time. Or nil if something went wrong.
}

-- Function for sorting probes by time
function ProbeBlending.ProbeLessThan(a, b)
    return EntityId.IsValid(a.Probe) and EntityId.IsValid(b.Probe) and a.Time < b.Time or
           EntityId.IsValid(a.Probe) and not EntityId.IsValid(b.Probe);
end

-- Extracts a floating point 24-hour time value from a probe entity name. The last four characters of the probe
-- name should be a 24 hour clock time value. For example, "1830" means "6:30pm" and returns a value of 18.5.
-- Returns -1 if there is a problem
function ProbeBlending.ExtractTimeValue(probeName)
    if probeName:len() < 4 then
        return -1;
    elseif probeName:len() == 4 and nil == probeName:sub(-4,-1):find("%d%d%d%d") then -- if only 4 characters, they must all be digits
        return -1
    elseif probeName:len() > 4 and nil == probeName:sub(-5,-1):find("[^%d]%d%d%d%d") then -- the number of time code digits shall be 4, no more, no less
        return -1
    else
        local hour = probeName:sub(-4,-3);
        local minutes = probeName:sub(-2,-1);
        return tonumber(hour) + tonumber(minutes)/60.0;
    end
end
```

```
-- This function is called upon activation to prepare self.ProbeData for processing
function ProbeBlending:ValidateAndSortProbeData()
    self.ProbeData = nil;

if(#self.Properties.Probes < 2) then
        Debug.Error(false, "Script requires at least 2 Probes");
        return;
    end

if(self.Properties.CycleTime <= 0 and not self.Properties.UseToD) then
        Debug.Error(false, "CycleTime must be > 0");
        return;
    end

-- Copies the probe data into a different table where it can be easily sorted.
    local probeDataTable = {};
    for i=0,#self.Properties.Probes,1 do
        local probe = self.Properties.Probes[i];
        if(EntityId.IsValid(probe)) then
            local currentProbeName = GameEntityContextRequestBus.Broadcast.GetEntityName(probe);
            local probeTime = ProbeBlending.ExtractTimeValue(currentProbeName);

if(probeTime < 0) then
                Debug.Error(false, "Probe Entity name '" .. currentProbeName .. "' does not end with a four-digit timecode");
                return;
            end

probeDataTable[i] = {Probe=probe, Time=probeTime};
        end
    end

-- Sorts the probes according to their time codes
    table.sort(probeDataTable, ProbeBlending.ProbeLessThan);

-- Further validates the data
    for i=1,#probeDataTable,1 do
        local currentProbe = probeDataTable[i].Probe;
        local currentProbeTime = probeDataTable[i].Time;

if(currentProbeTime < 0 or currentProbeTime > self.`MAX_TIME`)  then
            Debug.Error(false, "Probe time is out of range [0," .. self.`MAX_TIME` .. "]");
            return;
        end

if(i > 1) then
            local prevProbe = probeDataTable[i-1].Probe;
            local prevProbeTime = probeDataTable[i-1].Time;

if(prevProbeTime >= currentProbeTime) then
                Debug.Error(false, "Time values must increase");
                return;
            end
        end
    end

-- Saves data after it has been validated
    self.ProbeData = probeDataTable;
end

function ProbeBlending:OnActivate()
    -- Subscribes to per-frame tick updates
    self.tickBusHandler = TickBus.Connect(self);

self:ValidateAndSortProbeData();

self.time = 0;
end

function ProbeBlending:OnDeactivate()
    self.tickBusHandler:Disconnect();
end

-- Per-frame updates are processed here
function ProbeBlending:OnTick(deltaTime, timePoint)

local numProbes = #self.ProbeData;
    if(numProbes < 2) then return end

local currentTime = 0;

-- Updates currentTime
    if(self.Properties.UseToD) then
        currentTime = StarterGameTimeOfDayUtility.GetTimeOfDay();
    else
        local rate = 1.0 / self.Properties.CycleTime;
        self.time = self.time + deltaTime * rate;
        currentTime = (self.time % 1.0) * self.`MAX_TIME`;
    end

-- Finds pair of probes that surround currentTime
    local probeIndexA = -1;
    local probeIndexB = -1;
    for i=1,numProbes,1 do
        local currentProbe = self.ProbeData[i].Probe;
        local currentProbeTime = self.ProbeData[i].Time;

if(currentTime < currentProbeTime) then
            probeIndexB = i;
            if i == 1 then
                probeIndexA = numProbes;
            else
                probeIndexA = probeIndexB-1;
            end

break;
        end
    end

if(self.ProbeData[numProbes].Time <= currentTime) then
        probeIndexA = numProbes;
        probeIndexB = 1;
    end

-- This first sets all attenuation values to 0 before blending in the relevant two.
    for i=1,numProbes,1 do
        Light.Event.SetProbeFade(self.ProbeData[i].Probe, 0);
    end

-- Calculates the blend between the two bordering probes, such that the final color should be something like
    -- probeA * (1-blend) + probeB * blend
    local blend = 1.0;
    if(probeIndexA < probeIndexB) then
        blend = Math.LerpInverse(self.ProbeData[probeIndexA].Time, self.ProbeData[probeIndexB].Time, currentTime);
    elseif(probeIndexB < probeIndexA) then
        local passedTime = 0;

timeBetweenProbes = self.ProbeData[probeIndexB].Time + (self.`MAX_TIME` - self.ProbeData[probeIndexA].Time);
        if(0 <= currentTime and currentTime <= self.ProbeData[probeIndexB].Time) then
            passedTime = currentTime + (self.`MAX_TIME` - self.ProbeData[probeIndexA].Time);
        else
            passedTime = currentTime - self.ProbeData[probeIndexA].Time;
        end
        blend = passedTime / timeBetweenProbes;
    end

-- Applies the blend by setting probe fades for the two relevant probes
    if(self.Properties.Blend) then
        local priorityA = Light.Event.GetProbeSortPriority(self.ProbeData[probeIndexA].Probe);
        local priorityB = Light.Event.GetProbeSortPriority(self.ProbeData[probeIndexB].Probe);
        if(priorityA == priorityB) then
            -- Time-adjacent probes must have different priorities in order to know which one to fade out. We'll force one to be higher
            Light.Event.SetProbeSortPriority(self.ProbeData[probeIndexB].Probe, priorityB+1);
        end

if (priorityA > priorityB) then
            Light.Event.SetProbeFade(self.ProbeData[probeIndexA].Probe, 1-blend);
            Light.Event.SetProbeFade(self.ProbeData[probeIndexB].Probe, 1);
        else
            Light.Event.SetProbeFade(self.ProbeData[probeIndexA].Probe, 1);
            Light.Event.SetProbeFade(self.ProbeData[probeIndexB].Probe, blend);
        end
    else
        Light.Event.SetProbeFade(self.ProbeData[probeIndexA].Probe, 1);
        Light.Event.SetProbeFade(self.ProbeData[probeIndexB].Probe, 0);
    end

-- Generates debug output
    if self.Properties.ShowDebugOutput then
        local debugInfo = "Fades> ";
        for i=1,numProbes,1 do
            local currentProbe = self.ProbeData[i].Probe;
            local blendFactor = Light.Event.GetProbeFade(currentProbe);
            local currentProbeName = GameEntityContextRequestBus.Broadcast.GetEntityName(currentProbe);

debugInfo = debugInfo .. string.format("%s: %.2f | ", currentProbeName, blendFactor)
        end
        Debug.Log(debugInfo);
    end

end

return ProbeBlending
```

## Working with Database Libraries

### Working with Database Libraries

****

| --- |
| The tools and features described here are legacy. To work with legacy tools inside Lumberyard Editor, turn off the CryEntity Removal gem by way of the Project Configurator or the command line. For a deeper look at legacy functionality, consult the Lumberyard Legacy Reference. |

Lumberyard's **Database View** editor is where you manage and operate on the libraries holding your game items. You can attach new libraries or load existing ones into your level, as well as drop libraries from it. Inside any library you're able to sort items into your own custom groups, duplicate and edit them, hand items off to selected objects, and pull properties out of whatever is currently selected.

Across its tabs, the **Database View** editor presents these library categories:
+ **Entity Library**
+ **Prefabs Library**
+ **Vegetation**
+ **Particles**
+ **GameTokens**

The toolbar in the **Database View** editor lets you load, save, add new, or remove a library. Its drop-down menu holds the libraries you've already opened, and you choose any open one from that list. The **Add new item** tool (1) puts items into your library, **Clone library item** (2) makes a copy of an item that already exists, and **Remove item** (3) deletes one from the library. With **Assign item to selected objects** (4) you push the chosen item onto whatever objects are selected in your viewport, and **Get properties from selection** (5) grabs the properties of the viewport's selected object and applies them to the item picked in the item browser.

Pane (A), the item browser, lists the groups and items present in the current library. Pane (B), the properties pane, shows the properties of whichever item is selected in the item browser. A preview pane (C) appears on some tabs as well.

![[Image NOT FOUND]]

## Font Features

### Font Features

### Language-Specific Font Assets

Font Family XML definitions can be grouped using a `lang` attribute. That attribute signals the localization system to load font assets solely for the language that's currently active. For a sample, open the **Samples Project** and, within the **UI Editor**, open `dev/Gems/LyShineExamples/Assets/UI/Fonts/LyShineExamples/NotoSans/NotoSans.fontfamily`.

### Unique Characters

Certain languages carry a wide range of distinct characters. Font XML files include attributes that tune font texture resolution along with the number of slots set aside for holding unique characters. See Configuring Font Quality for further detail.

To watch unique character support work, open the **Samples Project**, then load the **UiFeatures** level. Hit **Ctrl+G** to play the game. Pick **Language Support**, then choose either **Unique Characters: 32px** or **Unique Characters: 64px**.
