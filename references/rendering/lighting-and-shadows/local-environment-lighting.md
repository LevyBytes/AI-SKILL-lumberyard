# Local Environment Lighting: Local Environment Lighting

<a id="source-local-environment-lighting"></a> <a id="source-local-environment-lighting-1"></a>

****

| --- |
| This topic references tools and features that are legacy. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem](../../components/cry-entity-removal-gem.md) using the Project Configurator or the command line. To learn more about legacy features, see the Lumberyard Legacy Reference. |

Local lighting in Lumberyard comes from local environment probes and the cubemaps they generate. These local cubemaps exist to light tighter areas with greater precision, making sure every part of your level gets accurate lighting that the global cubemap might miss. Within its set radius a local probe is automatically ranked above the global probe, and its results are layered on top of the global probe's. For more on global probes, see [Global Environment Lighting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enviro-lighting-global.md).

As you position environment probes throughout a level, mind the way probes are layered and ordered as you move from global to local probes.

**To generate a local cubemap**

1. From the **Rollup Bar**, under **Objects**, choose **Misc**, **EnvironmentProbe**.

1. Click to drop the probe into your level.

1. Under **EnvironmentProbe Params**, keep **cubemap_resolution** at 256, the default, which performs best.

1. Tick the **preview_cubemap** check box so the cubemap shows in your level.

1. Under **EnvironmentProbe Params** and under **EnvironmentProbe Properties**, set property values for the look you want. The table in [Global Environment Lighting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enviro-lighting-global.md) describes these properties.

1. Choose **Generate Cubemap**.

Lumberyard writes three textures into **textures\cubemaps*your_level*** — a diffuse map, a specular map, and the source `.tif` file.

1. Verify the cubemap by building a smooth, reflective sphere entity and placing it close to the probe. A surface that doesn't match its surroundings means the cubemap needs regenerating.

1. Choose **Generate Cubemap** once more. This folds in object reflections from the first generated cubemap for extra realism.

1. Hide the sphere entity by ticking its **HiddenInGame** check box, located under **Entity Params** in the **Rollup Bar**.
