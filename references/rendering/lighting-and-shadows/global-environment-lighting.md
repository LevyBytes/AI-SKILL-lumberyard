# Global Environment Lighting: Global Environment Lighting

<a id="source-global-environment-lighting"></a> <a id="source-global-environment-lighting-1"></a>

****

| --- |
| This topic references tools and features that are legacy. If you want to use legacy tools in Lumberyard Editor, disable the CryEntity Removal gem using the Project Configurator or the command line. To learn more about legacy features, see the Lumberyard Legacy Reference. |

Lighting a whole level globally is done with a global environment probe (sometimes called a global light probe) together with the cubemap it generates.

A great deal of Lumberyard's physically based lighting runs through environment probes — accurate shadow colors, ambient diffuse values, and specular reflections among them. Probes also supply bounce lighting, pulling colors from their surroundings and feeding them straight into the diffuse color of any materials within their radius.

As you position environment probes throughout a level, mind the way probes are layered and ordered as you move from global to local probes.

A global environment probe belongs in every level. Global probes blanket the whole level with ambient lighting computed from where the probe sits. Beyond a global probe, a level might also carry one or several local probes. See [Local Environment Lighting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enviro-lighting-local.md) for details on local probes.

The probe exposes a number of configurable properties, listed in the table that follows, all adjustable from the **Rollup Bar**.

EnvironmentProbe Properties

**Active**
Switches the probe on or off.

**BoxSizeX, BoxSizeY, BoxSizeZ**
Gives the probe's XYZ extent. Probes appear as cubes in the level. Use values big enough to cover the whole level when the probe is global.

**Diffuse**
Picks the light's diffuse color. Set to **255,255,255**.

**DiffuseMultiplier**
Brightens the light. Set to **1**.

**SpecularMultiplier**
Scales how bright the specular color is. Set to **1**.

**AffectsThisAreaOnly**
Set the parameter to **False** so the lights reach into other vis areas.

**AttenuationFalloffMax**
Tunes the falloff (0–1) so edges can be soft or hard. At 0.8, falloff kicks in at 80% along the box boundaries. Use **0** for a global probe, meaning no falloff.

**IgnoresVisAreas**
Decides whether the light reacts to vis areas. Set to **True** for a global probe.

**SortPriority**
Determines which probe carries more visual weight and thus ranks higher. Use **0** for a global probe, then raise the value on local probes, where larger numbers mean more localized probes.

**deferred_cubemap**
Points to where the cubemap texture file lives.

**BoxHeight**
Tunes the cubemap box's height.

**BoxLength**
Tunes the cubemap box's length.

**BoxProject**
Once enabled, Lumberyard takes the cubemap box's size into account.

**BoxWidth**
Tunes the cubemap box's width.

**To generate a global cubemap**

1. From the **Rollup Bar**, under **Objects**, choose **Misc**, **EnvironmentProbe**.

1. Click to drop the probe into your level.

1. Under **EnvironmentProbe Params**, keep **cubemap_resolution** at its default of **256** — the resolution that performs best.

1. Tick the **preview_cubemap** check box so the cubemap shows in your level.

1. Under **EnvironmentProbe Properties**, set the property values below to make the probe global:
   + **BoxSizeX**, **BoxSizeY**, and **BoxSizeZ** values: Large enough to span the entire level
   + **Diffuse **color value: 255, 255, 255
   + **DiffuseMultiplier** and **SpecularMultiplier** values: 1
   + **SortPriority**: 0
   + **AttenuationFalloffMax**: 0
   + **IgnoreVisAreas**: True (check box selected)

1. Choose **Generate Cubemap**. Lumberyard writes three textures into **textures\cubemaps*your_level*** — a diffuse map, a specular map, and the source `.tif` file.

1. Verify the cubemap by building a smooth, reflective sphere entity and placing it close to the probe. A surface that doesn't match its surroundings means the cubemap needs regenerating.

1. Choose **Generate Cubemap** once more. This folds in object reflections from the first generated cubemap for extra realism.

1. Hide the sphere entity by ticking its **HiddenInGame** check box, located under **Entity Params** in the **Rollup Bar**.
