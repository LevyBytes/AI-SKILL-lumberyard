# Blending Environment Probes: Day to Night Cycle Example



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
Illustration: Move all the environment probes into the parent entity, probe_set. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)).

1. In the **Entity Outliner**, do the following:

1. Select the **probe_set** entity.

1. Add the **Lua Script** component to the entity.

1. On the **Lua Script** component, find the **Script** property, click (**...**), then browse to and pick the `ProbeBlending.lua` file. See `ProbeBlending.lua`.
**Note**
To make the script file, paste the code into a plain text file. Change its extension to `.lua` and save it inside your project directory.

1. Still on the **Lua Script** component, under **Probes**, click **+** repeatedly until the count of **EntityId** slots matches how many probes you have.
Illustration: Create EntityID slots to match the number of environment probes in the Lua Script component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)).

1. Point every probe at a single **EntityId** probe slot belonging to the script. Within the **Entity Inspector**, click the target icon Illustration: Target picker icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)). beside an empty slot, then choose a probe in the **Entity Outliner**. Keep going until every slot has been filled.

The following example shows all the empty slots now populated. Until a probe is chosen, each **EntityId** box stays empty.
Illustration: Lua Script component with all probes selected. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)).

**Example**
The `ProbeBlending.lua` script follows. Using it requires that you be working in the StarterGame project.



Prerequisites: [owning Blending Environment Probes context](overview.md).
