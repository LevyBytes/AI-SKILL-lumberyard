# Blending Environment Probes: Dimmer and Night Light Example

<a id="source-dimmer-and-night-light-example"></a>

The scenario below shows how to dim a lamp. A room holds a dimmer lamp and a night light. As the lamp fades, the ambient lighting from the environment probes has to fade in step. The room never goes fully dark, thanks to the night light.

Illustration: Example dimmer and night light scene with Environment Probe components. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)).

**To set up the lights, environment probes, and script**

1. In Lumberyard Editor, do the following:

1.  [Create an entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) named **lamp**.

1. Add the **[Point Light](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-point-light.md)** component to the entity.

1.  For a high brightness, set these property values:
      + **Cast shadow spec**: `Low`
      + **Diffuse multiplier**: **4**
      + **Max Distance**: **10**

1. Create another entity named **nightlight** and do the following:

1. Add the **[Point Light](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-point-light.md)** component to the entity.

1.  For a low brightness, set these property values:
      + **Cast shadow spec**: `Low`
      + **Diffuse multiplier**: **1**
      + **Max Distance**: **10**

1. Create two [environment probes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md). Place them at one location and give them the same size. Name one **probe_light** and the other **probe_dark**.

1. For **probe_light**, set the [**Sort Priority**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md#component-environment-probe-settings) property to **1**. This is the probe that fades in and out.

1. For **probe_dark**, leave [**Sort Priority**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md#component-environment-probe-settings) at its default. It should read **0**.

1. The next step has you bake the **probe_light** entity. Baking means storing the environment probe's lighting information.

To bake the **probe_light**, do the following:

1. Select the **probe_light** entity.

1. In the **Entity Inspector**, under [**Cubemap generation**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md#component-environment-probe-cubemap), click **Generate**.

Once the cubemap is generated, the **Generate** button gives way to an **Add Bounce** button.

1. Click **Add Bounce** to rebake the probe with bounced light.

1. [Hide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-outliner-entities.md#component-entity-outliner-hiding) the **probe_light** entity. That keeps the **probe_light** entity's lighting from baking into the **probe_dark** entity.

1. To bake the **probe_dark** entity, do the following:

1. Select and [hide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-outliner-entities.md#component-entity-outliner-hiding) the **lamp** entity. That keeps the **lamp** entity's light from baking into the **probe_dark** entity.

1. Select the **probe_dark** entity.

1. In the **Entity Inspector**, under [**Cubemap generation**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md#component-environment-probe-cubemap), click **Generate**.

Once the cubemap is generated, the **Generate** button gives way to an **Add Bounce** button.

1. Click **Add Bounce** to rebake the probe with bounced light.

1. [Show (unhide)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-outliner-entities.md#component-entity-outliner-hiding) the **probe_light** and **lamp** entities.

1. Create an entity and do the following:

1. Add the **[Lua Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lua-script.md)** component to the entity.

1. In the **Lua Script** component, for the **Script** property, click the (**...**) icon, then browse to and select the `RoomLights.lua` file. See `[`RoomLights.lua`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md#room-light-example-script)`.
**Note**
To make the script file, paste the code into a text file. Change its extension to `.lua` and save it in your project directory.

1. In the **Lua Script** component, for the **LightEntity** property, click the target icon Illustration: Target picker icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)). and pick the **lamp** entity in the viewport. The **Entity Outliner** also works for selecting the **lamp** entity.

The **lamp** entity appears in the **LightEntity** box.

1. In the **Lua Script** component, for the **ProbeEntity** property, click the target icon Illustration: Target picker icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)). and pick the **probe_light** entity in the viewport.

The **Entity Outliner** also works for selecting the **probe_light** entity.

The **Lua Script** component should resemble this example:
Illustration: Lua Script component has LightEntity set to lamp, and ProbeEntity set to probe_light. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/level-blending-environment-probe.md)).

**Example**
Here is the `RoomLights.lua` script.


Prerequisites: [owning Blending Environment Probes context](overview.md).
