# Beam Emitter \(CPU\): Beam Emitter \(CPU\), Beam Emitter (CPU)

<a id="source-beam-emitter-cpu"></a> <a id="source-beam-emitter-cpu-1"></a>

The **Beam** emitter lays down a run of connected particles all at once, anchored between its origin and a target position you specify. Wave form attributes are also available to shape or animate the beam.

Below are the **Beam** emitter parameters (CPU).

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-emitter-shape-type-beam.md)

**Beam Emitter Parameters for CPU Attributes**

| Parameter | Description |
| --- | --- |
| Beam Lifetime | Sets the beam lifetime, in seconds. You must use this in conjunction with particle lifetime. Valid values: 0+Default value: 1 |
| Target Position | Specifies the XYZ position to set the beam target, offset from the origin. Default value: 0, 0, 15 |
| Random Target Offset | Randomizes the XYZ beam target, offset from the target position. Valid values: anyDefault value: 0, 0, 0 |
| Segment Type | Specifies how each segment generates over the length of the beam. Use Fixed to set the number of segments over the length. Use Length to set the length of each segment over the beam length. Valid values: **Fixed**, **Length**Default value: **Fixed** |
| Segment Count | Defines the number of segments with the Fixed type set. Valid values: 0+Default value: 10 |
| Segment Length | Defines the length of each segment with the Length type set. Valid values: 0+Default value: 5 |
| Texture Shift | Shifts the texture coordinate in the V direction at the specified rate. Valid values: 0+Default value: 0 |
| Up Vector for Waves | Specifies the XYZ vector on which the waveform occurs. Valid values: anyDefault value: 0, 0, 0 |
| Wave Form Source | Specifies the side of the beam from which to generate the waveform. Default value: **Origin** |
| Wave Form Type | Sets the behavior for the waveform. Default value: **None** |
| Wave Phase | Sets the position of the waveform at the specified source. A value of 360 completes one full cycle of the waveform. You can animate the beam waveform by using Emitter Lifetime, Pulse Period, and Strength over Emitter Lifetime in conjunction.  The beam animation is updated when a new one is spawned based on the **Beam Lifetime** parameter. A lower lifetime provides a smoother animation. The following example demonstrates the wave phase parameter: Beam lifetime = .01, Emitter lifetime = 2, Pulse period = 2, Up vector = 1, 0, 0, Wave form type = Sine, wave phase = 180 (with a curve set on **Strength over Emitter Lifetime**), Wave amplitude = 2, Wave frequency = 0.5Valid values: 0+Default value: 0 |
| Wave Amplitude | Sets the strength of the waveform deformation. Valid values: 0+Default value: 0 |
| Wave Frequency | Sets the number of wave cycles over the waveform length. Valid values: 0+Default value: 0 |
| Texture Mapping | Maps the assigned texture to each particle quad or across the trail stream. Default value: **Per Particle** |

**Note**
With only one light source present, some or all particles on **Trail** emitters can render unlit (black). It's most noticeable when the sun is the sole light and the time of day is set to noon. To fix it:
Drop an Environment Probe into the scene to supply indirect lighting. For more information, see [Environment Probe](../lighting-and-shadows/environment-probe/general-settings.md).
Switch on Environment Probe Lighting for the particle system by giving the Environment Probe Lighting parameter a value. A value of `0.5`, for example, applies the Environment Probe's light at half strength. For more information, see [Lighting Attribute](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-reference-lighting.md).
