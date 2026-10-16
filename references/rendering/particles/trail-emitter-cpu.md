# Trail Emitter \(CPU\)

<a id="source-trail-emitter-cpu-using-the-preview-panel-comment-attribute-configuration-attribute-"></a> <a id="source-overview"></a> <a id="source-trail-emitter-cpu"></a> <a id="source-trail-emitter-cpu-1"></a> <a id="source-particle-trail-visibility"></a>

The **Trail** emitter links particles to one another so a trailing streak forms as the system travels through space.

These are the parameters available for the **Trail** emitter.

**Trail Emitter Parameters**

| Parameter Function | Description |
| --- | --- |
| Connect to Origin | Ties a freshly spawned particle back to the origin. Default value: false |
| Texture Mirror | Flips alternating texture tiles. Default value: true |
| Texture Frequency | Sets how many texture wraps occur per trail emitter sequence, according to the Texture Mapping type. Valid values: 0+Default value: 1 |
| Lock Anchor Points | Pins the texture's UV anchor points in place instead of letting them track the emitter location. Default value: false |
| Texture Mapping | Maps the chosen texture either onto each particle quad or across the whole trail stream. Default value: **Per Particle** |

**Note**
With only one light source present, some or all particles on **Trail** emitters may render unlit (black). This shows up most clearly when the sun is the lone light source and the time of day is set to noon. To work around it:
Drop an Environment Probe into the scene so it produces indirect lighting. For details, see Environment Probe.
Switch on Environment Probe Lighting for the particle system by giving the Environment Probe Lighting parameter a value. As an example, `0.5` applies the Environment Probe's light at half intensity. For details, see Lighting Attribute.

### Particle Trail Visibility

A trail segment is drawn once the gap between its start and end grows past the **Min visible distance** value. You can opt to have trails that aren't moving, or moving too slowly, stop drawing on their own. That comes in handy for particle trail effects that should only appear while the emitter is in motion.

These are the movement parameters available for the **Trail** emitter.

**Related Movement Attributes**

| Parameter | Description |
| --- | --- |
| Min visible segment length | (Trail Emitter (CPU) only) Tail particles show only after they have traveled the set distance. Default value: false |
| Min visible distance | (Trail Emitter (CPU) only) Sets the smallest gap between a trail segment's start and end. Any segment shorter than this turns transparent. Valid values: 0+Default value: 0 |
