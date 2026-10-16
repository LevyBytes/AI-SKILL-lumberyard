# Converting Entities With The Legacy Converter: Light Entity, Light Entity with Lens Flare, Particle Effect Entity

<a id="source-light-entity"></a> <a id="source-light-entity-with-lens-flare"></a> <a id="source-particle-effect-entity"></a>

A light entity that has the **Planar Light** setting turned on becomes a component entity carrying an **Area Light** component.

A light entity whose **Projector** setting is set to **Texture** becomes a component entity carrying a **Projector Light** component.

A light entity that has neither the **Planar Light** setting nor a **Projector** set to **Texture** becomes a component entity carrying a **Point Light** component

| Settings in Light Entity | Converted Settings Common in Area Light, Projector Light, and Point Light Components |
| --- | --- |
| Entity Params : Outdoor Only | Options : Indoor Only |
| Entity Params : ViewDistanceMultiplier | Options : View distance multiplier |
| Entity Params : HiddenInGame | Visible |
| Entity Properties : Active | On initially |
| Entity Properties : Color : Diffuse | General Settings : Color |
| Entity Properties : Color : DiffuseMultiplier | General Settings : Diffuse multiplier |
| Entity Properties : Color : SpecularMultiplier | General Settings : Specular multiplier |
| Entity Properties : Options : AffectsThisAreaOnly | Options : Affects this area only |
| Entity Properties : Options : AffectsVolumetricFogOnly | Options : Volumetric fog only |
| Entity Properties : Options : Ambient | General Settings : Ambient |
| Entity Properties : Options : IgnoresVisArea | Options : Ignore vis areas |
| Entity Properties : Options : VolumetricFog | Options : Volumetric fog |
| Entity Properties : Style : LightStyle | Animation : Style |
| Entity Properties : Style : AnimationSpeed | Animation : Speed |
| Entity Properties : Style : AnimationPhase | Animation : Phase |
| Entity Properties : Shadows : CastShadows (spec) | Options : Cast shadow spec |
| The following settings appear only in the Entity Inspector when the setting Cast shadow spec has any value, expect Never. |  |
| Entity Properties : Shadows : ShadowBias | Shadow Settings : Shadow bias |
| Entity Properties : Shadows : ShadowResolutionScale | Shadow Settings : Shadow resolution scale |
| Entity Properties : Shadows : ShadowSlopeBias | Shadow Settings : Shadow slope bias |
| Entity Properties : Shadows : ShadowUpdateMinRadius | Shadow Settings : Shadow update radius |
| Entity Properties : Shadows : ShadowUpdateRatio | Shadow Settings : Shadow update ratio |

| Settings in Light Entity | Converted Settings in Projector Light Component |
| --- | --- |
| AttenuationBulbSize | Projector Light Settings : Attenuation bulb size |
| Projector : ProjectNearPlane | Projector Light Settings : Near plane |
| Projector : ProjectorFov | Projector Light Settings : FOV |
| Projector : Texture | Projector Light Settings : Texture |
| Radius | Projector Light Settings : Max distance |

| Settings in Light Entity | Converted Settings in Area Light Component |
| --- | --- |
| Radius | Area Light Settings : Max distance |
| Shape : SourceDiameter | Area Light Settings : Area height |
| Shape : SourceWidth | Area Light Settings : Area width |

| Settings in Light Entity | Converted Settings in Point Light Component |
| --- | --- |
| AttenuatioinBulbSize | Point Light Settings : Attenuation bulb size |
| Radius | Point Light Settings : Max distance |

### Light Entity with Lens Flare

A light entity that has a lens flare becomes a component entity carrying a **Lens Flare** component plus a light component.

Whatever lens flare asset was assigned to the light entity carries over into the **Lens Flare** component settings **Library** and **Lens flare**.

| Settings in Light Entity | Converted Settings in Point Light Component |
| --- | --- |
| Entity Properties : Style : FlareFOV | Flare Settings : FOV |

### Particle Effect Entity

A particle effect entity becomes a component entity carrying a **Particle** component.

| Settings in Particle Effect Entity | Settings in Particle Component |
| --- | --- |
| ParticleEntity Properties : Prime | Spawn Settings : Pre-Roll |
| ParticleEntity Properties : CountScale | Spawn Settings : Count scale |
| ParticleEntity Properties : TimeScale | Spawn Settings : Time scale |
| ParticleEntity Properties : PulsePeriod | Spawn Settings : Pulse period |
| ParticleEntity Properties : Scale | Spawn Settings : Speed scale |
| ParticleEntity Properties : Strength | Spawn Settings : Strength curve time |
| Audio : EnableAudio | Audio Settings : Enable audio |
| Audio : Rtpc | Audio Settings : Audio RTPC |


Prerequisites: [owning Converting Entities With The Legacy Converter context](converting-your-legacy-entities.md).
