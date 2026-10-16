# Converting Entities With The Legacy Converter

<a id="source-brush-geom-and-simple-entities"></a> <a id="source-camera-entity"></a> <a id="source-camera-target-entity"></a> <a id="source-comment-entity"></a> <a id="source-environment-probe-entity"></a> <a id="source-decal-entity"></a>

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


Prerequisites: [owning Converting Entities With The Legacy Converter context](converting-your-legacy-entities.md).
