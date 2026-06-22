# Lightning

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Lightning

****

| --- |
| This feature is in [preview] release and is subject to change. |

A single bolt of lightning can be produced with the **Lightning** component. Inside Lumberyard Editor, you attach the **Lightning** component to entities and later fire it off from Lua or Script Canvas. The component works best inside a dynamic slice paired with a spawning system. Once the **Lightning** component completes its effect, its entity is torn down automatically. That automatic cleanup means you can spawn **Lightning**-bearing entities without hand-managing how long each one lives.

**Note**
The Lightning gem has to be turned on before the **Lightning** component will work. See [Lightning Arc Gem](gems-system-gem-lightning-arc.md) for details.

On its own the **Lightning** component renders nothing visible. What it actually does is coordinate the timing across a set of entities you give it. Combine the following components to build the lightning bolt effect:
+  **[Particle](component-particle.md)** component emitter to draw the bolt itself.
+ A **Light** component supplying dynamic light and shadows. Any light component works, though the **[Point Light](component-point-light.md)** component is the suggested choice.
+ **[Sky Highlight](component-sky-highlight.md)** component to deliver the bright flash overhead.
+ **[Audio Trigger](component-audio-trigger.md)** and **[Audio Proxy](component-audio-proxy.md)** components for the thunder's rumble.
+ The **Lightning** component itself, orchestrating the timing and intensity of the other entities so they read as one lightning flash.

**Example**
Across a small region, the **Lightning** component spawns at random.

![[Add the Lightning component to your entity to enable lightning effects in your level.]]

**Contents**
+ [Lightning Component Properties](#component-lightning-properties)
  + [Lightning Bolt](#component-lightning-bolt)
  + [SkyHighlight](#component-lightning-skyhighlight-)
  + [Light](#component-lightning-light-)
  + [Audio](#component-lightning-audio-)
+ [EBus Request Bus Interface](#component-lightning-ebus-request)
  + [StartEffect](#lightning-ebus-start-effect)
  + [SetStartOnActivate](#lightning-ebus-set-start-on-activate)
  + [GetStartOnActivate](#lightning-ebus-get-start-on-activate)
  + [SetRelativeToPlayer](#lightning-ebus-set-relative-to-player)
  + [GetRelativeToPlayer](#lightning-ebus-get-relative-to-player)
  + [SetLightningParticleEntity](#lightning-ebus-set-lightning-particle-entity)
  + [GetLightningParticleEntity](#lightning-ebus-get-lightning-particle-entity)
  + [SetLightEntity](#lightning-ebus-set-light-entity)
  + [GetLightEntity](#lightning-ebus-get-light-entity)
  + [SetSkyHighlightEntity](#lightning-ebus-set-sky-high-light-entity)
  + [GetSkyHighlightEntity](#lightning-ebus-get-sky-high-light-entity)
  + [SetAudioEntity](#lightning-ebus-set-audio-entity)
  + [GetAudioEntity](#lightning-ebus-get-audio-entity)
  + [SetSpeedOfSoundScale](#lightning-ebus-set-speed-of-sound-scale)
  + [GetSpeedOfSoundScale](#lightning-ebus-get-speed-of-sound-scale)
  + [SetLightRadiusVariation](#lightning-ebus-set-light-radius-variation)
  + [GetLightRadiusVariation](#lightning-ebus-get-light-radius-variation)
  + [SetLightIntensityVariation](#lightning-ebus-set-light-intensity-variation)
  + [GetLightIntensityVariation](#lightning-ebus-get-light-intensity-variation)
  + [SetParticleSizeVariation](#lightning-ebus-set-particle-size-variation)
  + [GetParticleSizeVariation](#lightning-ebus-get-particle-size-variation)
  + [SetLightningDuration](#lightning-ebus-set-lightning-duration)
  + [GetLightningDuration](#lightning-ebus-get-lightning-duration)
  + [Request Bus Example Script](#lightning-ebus-example-script)

### Lightning Component Properties

These are the properties exposed by the **Lightning** component:

**Start on Activate**
Controls whether the lightning effect kicks off as soon as the **Light** component becomes active.

**Relative to Player**
Controls whether the lightning effect is positioned relative to the currently active camera.

**Duration**
How many seconds the lightning strike runs for.
The particle effect plays across the stated duration; the lighting may flash several times, depending on how fast the light intensity fades out.

### Lightning Bolt

These are the lightning bolt options on the **Lightning** component:

**Particle Entity**
(Optional) An entity carrying a **[Particle](component-particle.md)** component that draws the bolt. That particle can fire more than once over the course of the effect.

**Size Variation**
Determines how much random shift is applied to the particle entity's global size parameter. See [SetParticleSizeVariation](#lightning-ebus-set-particle-size-variation) for details.

### SkyHighlight

These are the sky highlight options on the **Lightning** component:

**Sky Highlight Entity**
(Optional) An entity carrying a **Sky Highlight** component that flashes light across the sky. Whatever you set on the **Sky Highlight** component is honored.

### Light

These are the light options on the **Lightning** component:

**Light Entity**
(Optional) An entity carrying a **Light** component that supplies the dynamic lightning. The **Light** component's settings stay the same, except its intensity and radius get adjusted.
(**[Point Light](component-point-light.md) is recommended)**

**Radius Variation**
Determines how much random shift is applied to the light's radius. See [SetLightRadiusVariation](#lightning-ebus-set-light-radius-variation) for details.

**Intensity Variation**
Determines how much random shift is applied to the light's intensity. See [SetLightIntensityVariation](#lightning-ebus-set-light-intensity-variation) for details.

### Audio

These are the audio options on the **Lightning** component:

**Audio Entity**
An entity that already has the **[Audio Trigger](component-audio-trigger.md)** and **[Audio Proxy](component-audio-proxy.md)** components on it. Those components must be present for audio to play. Optionally, you can also attach an **[Audio Rtpc](component-audio-rtpc.md)** component. The audio components play sound based on how far away the listener is.

**Speed of Sound Scale**
Determines how long, in seconds, sound takes to reach the listener. See [SetSpeedOfSoundScale](#lightning-ebus-set-speed-of-sound-scale) for details.

### EBus Request Bus Interface

To talk to the other components in your game, call the request functions below over the EBus interface. This EBus lets you address an entity that carries an attached **Lightning** component. It is reachable both at game run time and during editing, from C++, Lua, and the **Script Canvas** editor.

To read more about the event bus (EBus) interface, refer to [Working with the Event Bus (EBus) system](ebus-intro.md).

### StartEffect

Turns the lightning effect on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetStartOnActivate

Sets whether the lightning effect begins once the **Lightning** component activates.

**Note**
This function only matters at edit time.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetStartOnActivate

Yields `true` when the lightning effect is set to begin upon **Lightning** component activation.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetRelativeToPlayer

Sets whether the lightning effect's starting point is positioned relative to the player camera.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetRelativeToPlayer

Yields `true` when the lightning effect's start is positioned relative to the player camera.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### SetLightningParticleEntity

Assigns the entity holding the **[Particle](component-particle.md)** component that serves as the lightning particle.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetLightningParticleEntity

Yields the entity holding the **[Particle](component-particle.md)** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetLightEntity

Assigns the entity holding the **Light** component used for the lightning effects.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetLightEntity

Yields the entity holding the **Light** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetSkyHighlightEntity

Assigns the entity that holds the **Sky Highlight** component for this effect.

That entity gets destroyed once the effect ends.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### GetSkyHighlightEntity

Yields the entity that holds the **Sky Highlight** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetAudioEntity

Assigns the entity that holds the audio component for this effect.

For audio to play, the entity needs the **[Audio Trigger](component-audio-trigger.md)** and **[Audio Proxy](component-audio-proxy.md)** components, plus an optional **[Audio Rtpc](component-audio-rtpc.md)** component. With an audio component absent, the lightning effect might behave unexpectedly.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetAudioEntity

Yields the entity that holds the audio component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetSpeedOfSoundScale

Assigns the speed-of-sound scale for this effect. Reach for this parameter when you want the audio to arrive sooner or later but would rather not relocate the lightning effect.

**Note**
Sound moves at 340.29 meters per second. Setting this to `0.5` cuts the travel time of this effect's sound to the player in half.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetSpeedOfSoundScale

Yields the speed-of-sound scale for this effect.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightRadiusVariation

Assigns the amount of random variation layered onto the light's radius.

The variation is expressed as a percentage of the radius. With a value of `0.2`, anywhere from –20% to 20% of the radius value is folded back into the light's radius.

So if the radius is `5.0` and the variation is `0.2`, the radius spans: 5.0 +/– (5.0 * 0.2), that is, 5.0 +/– 20% of 5.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightRadiusVariation

Yields the amount of random variation applied to the light's radius.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightIntensityVariation

Assigns the amount of random variation layered onto the **Light** component's diffuse and specular multipliers.

The **Light** component derives the intensity from how long the lightning effect lasts. This value is a percentage of that derived intensity. With a value of `0.2`, anywhere from –20% to 20% of the intensity is folded back into the light's diffuse and specular multipliers.

So if the intensity is `10.0` and the variation is `0.3`, the range works out to: 10.0 +/– (10.0 * 0.3), that is, 10.0 +/– 30% of 10.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetLightIntensityVariation

Yields the amount of random variation applied to the light's diffuse and specular multipliers.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetParticleSizeVariation

Assigns the amount of random variation layered onto the particle's size.

The variation is a percentage of the **[Particle](component-particle.md)** component's **Global size scale** parameter. With a value of `0.2`, anywhere from –20% to 20% of the particle's global size is folded back into the size of the particles emitted.

So if the particle size is `1.0` and the variation is `0.5`, the range works out to: 1.0 +/– (1.0 * 0.5), that is, 1.0 +/– 50% of 1.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetParticleSizeVariation

Yields the amount of random variation applied to the particle's size.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningDuration

Assigns how many seconds the lightning strike persists. The value governs how long the lightning particle effect runs. Throughout that window, the sky highlight and light may keep flashing.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetLightningDuration

Yields how many seconds the lightning strike persists.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### Request Bus Example Script

```
function example:OnActivate()
    LightningComponentRequestBus.Event.StartEffect(self.entityId)
end
```
