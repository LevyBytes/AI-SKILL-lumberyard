# Blending Environment Probes: Blending Environment Probes, Working With Database Libraries, Font Features, Overview, Blending Environment Probes

<a id="source-blending-environment-probes-working-with-database-libraries-font-features"></a> <a id="source-overview"></a> <a id="source-blending-environment-probes"></a> <a id="source-blending-environment-probes-1"></a>

An **[Environment Probe](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md)** component lets you dial in the visual quality a space calls for. Environment probes feed into the right reflections, ambient diffuse values, particle diffuse values, and shadow colors.

Every environment probe in a scene captures ambient lighting data. That probe data stays fixed even as other lights in the scene shift position or brightness. The result can look unnatural — picture the sun setting while objects remain brightly lit by a daytime-lighting probe.

For lighting transitions that read convincingly:
+ Build several environment probes, each standing in for a different lighting condition.
+ Write a script that blends them and keeps them in step with the scene's dynamic lights.

As the sun travels from noon toward dusk, for instance, a script gradually crossfades the brighter environment probes into darker ones. A believable full day-to-night cycle might call for eight or more probes.

Environment probes carry a **Probe Fade** property that fades the probe out. You can drive the **Probe Fade** property from Script Canvas, Lua, and the Track View. The property accepts a value from `0.0` to `1.0` standing for a percentage of ambient lighting. Take two overlapping environment probes: ordinarily the higher-priority probe (Probe A) masks the lower-priority one (Probe B), and only Probe A lights objects there. But drop Probe A's **Probe Fade** to **0.5**, and Probe A supplies half the ambient lighting while Probe B supplies the rest.

For how to add an environment probe to a scene, see [Working with Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working.md) and [Environment Probe](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-environment-probe.md). Step-by-step instructions are also available at [Lighting the Environment] in the *Amazon Lumberyard Getting Started Guide*.

**Topics**
+ [Dimmer and Night Light Example](dimmer-and-night-light-example.md)
+ [Day to Night Cycle Example](day-to-night-cycle-example.md)
