# Particle: Particle, Particle Component Properties, EBus Request Bus Interface

<a id="source-particle"></a> <a id="source-particle-1"></a> <a id="source-particle-component-properties"></a> <a id="source-ebus-request-bus-interface-1"></a>

To drop a single particle emitter onto an entity, use the **Particle** component. A single entity can hold several **Particle** components.

### Particle Component Properties

Illustration: Particle component properties ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)).

These are the properties exposed by the **Particle** component:

****

| Name | Description |
| --- | --- |
| Visible | When on, draws the emitter. |
| Enable | When on, switches the particle effect on. |
| Particle effect library | Names the particle effect library to use. The **Particle** component pulls its effects out of an XML file. |
| Emitters | Once a particle effect library is named, choose an emitter from the list. Should none be listed, build them in the [**Particle Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor.md). |
| Color tint | Tint the effect by picking a color from the swatch. |
| Pre-Roll | When on, the emitter acts as if it had already been running forever. |
| Count scale | Scales the particle count. Valid values: `0` to `1000` Default value: `1` |
| Time scale | Scales how fast the emitter's time advances. Valid values: `0` to `1000` Default value: `1` |
| Pulse period | Sets how often the emitter restarts.  Default value: `1` |
| Global size scale | Scales every effect size at once. Valid values: `1` to `100` Default value: `1` |
| Particle size scale x | Scales particle size along the x-axis. Valid values: `1` to `100` |
| Particle size scale y | Scales particle size along the y-axis. Valid values: `1` to `100` |
| **Particle size scale z** | Scales particle size along the z-axis. Only geometry particles are affected. See the [Geometry](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-reference-particles.md#geometry-attribute) parameter for more. Valid values: `1` to `100` |
| Particle size scale random | Adds randomness to the particle size scale. Valid values: `0` to `1` |
| Speed scale | Scales the speed at which particles are emitted. Valid values: `1` to `1000` |
| Strength Curve Time | Drives all **Strength Over Emitter Life** curves. Rather than the real emitter lifetime, those curves read this **Strength Curve Time** parameter. Anything negative is disregarded. Valid values: `-1` to `1` |
| Ignore rotation | When on, disregards the entity's rotation. |
| Not attached | When on, disregards the entity's position, so the emitter stops tracking its entity. |
| Register by bounding box | When on, relies on the bounding box rather than the entity's position to show up in the visible area. |
| Use LOD | When off, disregards the emitter's level of detail ([LOD]). |
| Target Entity | Points emitters that have **Target Attraction** or similar features on at the chosen target entity. See [Movement Attribute](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-reference-movement.md) for more. |
| View distance multiplier | Tunes the farthest view distance. A value of `1` keeps the default, while `1.1` pushes it 10% past the default.  Use `100` for unlimited visibility. Valid values: `0` to `100` |
| Use VisAreas | Lets visible areas govern whether this component shows. |
| Enable audio | When on, switches audio on. |
| Audio RTPC | Choose the audio [Real-Time Parameter Control (RTPC)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/audio-default-controls.md) that this particle effect instance drives. |

### EBus Request Bus Interface

To talk to the other components in your game, call the request function below over the EBus (event bus) interface.

For more details, see [Working with the Event Bus (EBus) system](../../components/ebus/working-with-the-event-bus-ebus-system.md).

****

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Hide | Hides the emitter. | None | None | Yes |
| Show | Shows the emitter. | None | None | Yes |
| SetVisibility | Sets an explicit value for emitter visibility. | Boolean | None | Yes |

**Example**
The script below works through the EBus interface.

```
function example:OnActivate()
    ParticleComponentRequestBus.Event.Show(self.entityId)
    ParticleComponentRequestBus.Event.Hide(self.entityId)
    ParticleComponentRequestBus.Event.SetVisibility(self.entityId, false)
end
```
