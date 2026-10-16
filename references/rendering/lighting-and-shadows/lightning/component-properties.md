# Lightning: Lightning, Lightning Component Properties, Lightning Bolt

<a id="source-lightning"></a> <a id="source-lightning-1"></a> <a id="source-lightning-component-properties"></a> <a id="source-lightning-bolt"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

A single bolt of lightning can be produced with the **Lightning** component. Inside Lumberyard Editor, you attach the **Lightning** component to entities and later fire it off from Lua or Script Canvas. The component works best inside a dynamic slice paired with a spawning system. Once the **Lightning** component completes its effect, its entity is torn down automatically. That automatic cleanup means you can spawn **Lightning**-bearing entities without hand-managing how long each one lives.

**Note**
The Lightning gem has to be turned on before the **Lightning** component will work. See [Lightning Arc Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-lightning-arc.md) for details.

On its own the **Lightning** component renders nothing visible. What it actually does is coordinate the timing across a set of entities you give it. Combine the following components to build the lightning bolt effect:
+  **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component emitter to draw the bolt itself.
+ A **Light** component supplying dynamic light and shadows. Any light component works, though the **[Point Light](../point-light/general-settings.md)** component is the suggested choice.
+ **[Sky Highlight](sky-highlight.md)** component to deliver the bright flash overhead.
+ **[Audio Trigger](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-trigger.md)** and **[Audio Proxy](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-audio-proxy.md)** components for the thunder's rumble.
+ The **Lightning** component itself, orchestrating the timing and intensity of the other entities so they read as one lightning flash.

**Example**
Across a small region, the **Lightning** component spawns at random.

Illustration: Add the Lightning component to your entity to enable lightning effects in your level. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/)).

**Contents**
+ [Lightning Component Properties](component-properties.md)
  + [Lightning Bolt](component-properties.md)
  + [SkyHighlight](sky-highlight.md)
  + [Light](sky-highlight.md)
  + [Audio](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning.md#component-lightning-audio-)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning.md#component-lightning-ebus-request)
  + [StartEffect](sky-highlight.md)
  + [SetStartOnActivate](sky-highlight.md)
  + [GetStartOnActivate](sky-highlight.md)
  + [SetRelativeToPlayer](set-relative-to-player.md)
  + [GetRelativeToPlayer](set-relative-to-player.md)
  + [SetLightningParticleEntity](set-relative-to-player.md)
  + [GetLightningParticleEntity](set-relative-to-player.md)
  + [SetLightEntity](set-relative-to-player.md)
  + [GetLightEntity](set-relative-to-player.md)
  + [SetSkyHighlightEntity](set-sky-highlight-entity.md)
  + [GetSkyHighlightEntity](set-sky-highlight-entity.md)
  + [SetAudioEntity](set-sky-highlight-entity.md)
  + [GetAudioEntity](set-sky-highlight-entity.md)
  + [SetSpeedOfSoundScale](set-sky-highlight-entity.md)
  + [GetSpeedOfSoundScale](get-speed-of-sound-scale.md)
  + [SetLightRadiusVariation](get-speed-of-sound-scale.md)
  + [GetLightRadiusVariation](get-speed-of-sound-scale.md)
  + [SetLightIntensityVariation](get-speed-of-sound-scale.md)
  + [GetLightIntensityVariation](get-speed-of-sound-scale.md)
  + [SetParticleSizeVariation](set-particle-size-variation.md)
  + [GetParticleSizeVariation](set-particle-size-variation.md)
  + [SetLightningDuration](set-particle-size-variation.md)
  + [GetLightningDuration](set-particle-size-variation.md)
  + [Request Bus Example Script](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-lightning.md#lightning-ebus-example-script)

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
(Optional) An entity carrying a **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component that draws the bolt. That particle can fire more than once over the course of the effect.

**Size Variation**
Determines how much random shift is applied to the particle entity's global size parameter. See [SetParticleSizeVariation](set-particle-size-variation.md) for details.
