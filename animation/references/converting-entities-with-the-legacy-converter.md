# Converting Entities With The Legacy Converter

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Converting Entities with the Legacy Converter

This feature ships as a preview release and may still change.

The Legacy Converter takes your legacy entities (CryEntities) and rebuilds them as new component entities. Lumberyard Editor is on track to drop legacy features down the road. Running the Legacy Converter sweeps every legacy entity in the level at once; there's no way to pick which ones to convert or leave alone. And once an entity has been converted, there's no path back to a legacy entity.

**Topics**
+ Converting Your Legacy Entities
+ List of Legacy Entity Conversions

### Converting Your Legacy Entities

Whenever a level holds legacy entities, Lumberyard Editor spots them and asks you to convert.

**To convert your legacy entities**

1. To bring up the Legacy Converter, do any one of these:
   + With the CryEntity Removal gem turned on, loading a level that holds legacy entities opens the Legacy Converter automatically.
   + From Lumberyard Editor, choose **File**, **Upgrade Legacy Entities**.
**Note**
Turning on the CryEntity Removal gem shuts off every legacy feature in Lumberyard Editor. See the CryEntity Removal Gem for more.

1. A dialog box tells you how many legacy entities the level holds. Choose **Convert Entities**.

A progress bar comes up tracking how many entities the Legacy Converter is working through. Expect the conversion to run for several seconds.

1. When the run finishes, the dialog box reports how many entities converted and how many didn't. Check the **Status** and **Message** columns for the details. Choose **OK**.
**Note**
Should the Legacy Converter fail on an entity, a **Conversion Error** dialog box pops up listing how many entities went unconverted. With the CryEntity Removal gem turned on, those unconverted entities stay in the level but can't be edited. Choose **View Log** for more, or choose **Export Log** to write the conversion log out as a `.csv` file.

### List of Legacy Entity Conversions

Each legacy entity is remapped by the Legacy Converter to its matching component entity. For the full roster of legacy entities, see the Entity Reference in the *Amazon Lumberyard Legacy Reference*.

A converted entity holds the same spot in the viewport as before. See Using the Viewport for more.

**Note**
A few legacy entities can't be converted yet.

The tables that follow show what each one converts into.

**Contents**
+ Area Box Entity
+ Area Sphere Entity
+ Brush, Geom, and Simple Entities
+ Camera Entity
+ Camera Target Entity
+ Comment Entity
+ Environment Probe Entity
+ Decal Entity
+ Designer Objects
+ Groups and Layers
+ Light Entity
+ Light Entity with Lens Flare
+ Particle Effect Entity
+ Proximity Trigger Entity
+ Tag Point Entity

### Area Box Entity

An area box entity becomes a component entity carrying a **Box Shape** component.

| Settings in Area Box Entity | Converted Settings in Box Shape Component |
| --- | --- |
| Width | Dimensions : x |
| Length | Dimensions : y |
| Height | Dimensions : z |

### Area Sphere Entity

An area sphere entity becomes a component entity carrying a **Sphere Shape** component.

| Settings in Area Sphere Entity | Converted Settings in Sphere Shape Component |
| --- | --- |
| Radius | Radius |

### Brush, Geom, and Simple Entities

Brush, geom, and simple entities each become a component entity carrying either a **Mesh** component or a **Skinned Mesh** component, whichever fits the asset type.

| Settings in Brush, Geom, and Simple Entities | Converted Settings in Mesh or Skinned Mesh Components |
| --- | --- |
| Geometry (set to `.cdf` files) | Character Definition (Skinned Mesh component) |
| Geometry (set to non `.cdf` file) | Static asset (Mesh component) |

### Camera Entity

A camera entity becomes a component entity carrying a **Camera** component.

| Settings in Camera Entity | Converted Settings in Camera Component |
| --- | --- |
| FOV | Field of View |
| NearZ | Near Clip Distance |
| FarZ | Far Clip Distance |

### Camera Target Entity

A camera target entity turns into an empty component entity.

### Comment Entity

A Comment entity becomes a component entity carrying a **Comment** component.

| Settings in Comment Entity | Converted Settings in Comment Component |
| --- | --- |
| Text | Comment |

### Environment Probe Entity

An environment probe entity becomes a component entity carrying an **Environment Probe** component.

| Settings in Environment Probe Entity | Converted Settings in Environment Probe Component |
| --- | --- |
| EnvironmentProbe Params : cubemap_resolution | Environment Probe Settings : Resolution |
| EnvironmentProbe Params : Outdoor Only | Options : Indoor only |
| EnvironmentProbe Params : ViewDistanceMultiplier | Options : View distance multiplier |
| EnvironmentProbe Properties : Active | On initially |
| EnvironmentProbe Properties : BoxSizeX | Environment Probe Settings : Area dimensions : X |
| EnvironmentProbe Properties : BoxSizeY | Environment Probe Settings : Area dimensions : Y |
| EnvironmentProbe Properties : BoxSizeZ | Environment Probe Settings : Area dimensions : Z |
| Color : Diffuse | General Settings : Color |
| Color : DiffuseMultiplier | General Settings : Diffuse multiplier |
| Color : SpecularMultiplier | General Settings : Specular multiplier |
| Options : AffectVolumetricFogOnly | Options : Volumetric fog only |
| Options : AttenuatioinFallofMax | Environment Probe Settings : Attenuation fall off |
| Options : IgnoresVisAreas | Options : Ignore vis areas |
| Options : Sort Priority | Environment Probe Settings : Sort priority |
| Options : VolumetricFog | Options : Volumetric fog |
| OptionsAdvanced : deferred_cubemap | Cubemap generation: Cubemap asset |
| Projection : BoxHeight | Environment Probe Settings : Box height |
| Projection : BoxLength | Environment Probe Settings : Box length |
| Projection : BoxProject | Environment Probe Settings : Box projected |
| Projection : BoxWidth | Environment Probe Settings : Box width |

### Decal Entity

A decal entity becomes a component entity carrying a **Decal** component.

| Settings in Decal Entity | Converted Settings in Decal Component |
| --- | --- |
| Entity : Mtl | Decal Settings : Material |
| Entity : MinSpec | Decal Settings : Minimum spec |
| Entity Params : ProjectType | Decal Settings : Projection type |
| Entity Params : Deferred | Decal Settings : Deferred |
| Entity Params : View Distance Multiplier | Options : View distance multiplier |
| Entity Params : SortPriority | Decal Settings : View distance multiplier |
| Entity Params : Projection Depth (Deferred) | Decal Settings : Depth |

### Designer Objects

For designer objects, the Legacy Converter produces a component entity that carries these components:
+ **Mesh**
+ **Static Physics** component.
+ **Mesh Collider**

The Legacy Converter turns each designer object's original shape into a `.cgf` file, which it writes into your game project directory.

| Settings in Designer Object | Converted Settings in Mesh Component |
| --- | --- |
| Geometry | Mesh asset (`.cgf` file) |

**Example**

1. Say you have a legacy designer object called *Designer1* in the shape of a sphere.

1. Running it through the Legacy Converter yields an entity that carries the **Mesh**, **Static Physics**, and **Mesh Collider** components.

1. The Legacy Converter writes out a `.cgf` file into the `lumberyard_version\dev\game-project\Objects\DesignerConversion\level-name\` directory.

1. Inside the **Mesh** component, the **Mesh asset** property now references this `Designer1.cgf` file. The entity matches the shape of the original designer object.

**Note**
Once a designer object has been converted into a component entity, it's no longer editable. You can still build your object with the legacy **Designer Tool** and run the conversion over again. See Using the Designer Tool in the *Amazon Lumberyard Legacy Reference* for more.

### Groups and Layers

Each group and layer becomes an empty component entity that keeps its original name.

Any legacy entities that sat inside legacy groups or layers end up nested under the new component entities, preserving the same hierarchy.

When a legacy entity is in both a layer and a group, its converted component entity lands under the converted group component entity, and it also shows up as a child of the converted layer component entity.

**Example**

1. Suppose your level holds these legacy entities:
   + LegacyEntityA, LegacyEntityB and LegacyEntityC are grouped under LegacyGroupA, so the hierarchy appears as: LegacyGroupA [LegacyEntityA, LegacyEntityB, LegacyEntityC]
   + LegacyEntityA belongs to LegacyLayerA, so the hierarchy appears as: LegacyLayerA [LegacyEntityA]

1. You run the Legacy Converter over your entities.

1. The converted entities take on the following hierarchy:

ComponentEntityLayerA [ComponentEntityGroupA[ComponentEntityA, ComponentEntityB, ComponentEntityC]]

### Light Entity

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

### Proximity Trigger Entity

A proximity trigger entity becomes a component entity carrying both a **Box Shape** component and a **Trigger Area** component.

| Settings in Proximity Trigger Entity | Converted Settings in Box Shape Component |
| --- | --- |
| Entity Properties : DimX | Dimensions : x |
| Entity Properties : DimY | Dimensions : y |
| Entity Properties : DimZ | Dimensions : z |

### Tag Point Entity

A tag point entity turns into an empty component entity.
