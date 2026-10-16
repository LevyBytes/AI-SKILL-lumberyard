# Adding 3D Cloud Shadows: Adding 3D Cloud Shadows

<a id="source-adding-3d-cloud-shadows"></a> <a id="source-adding-3d-cloud-shadows-1"></a>

****

| --- |
| This topic references tools and features that are legacy. To use legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem with the Project Configurator or the command line. For more on legacy features, see the Lumberyard Legacy Reference. |

Rather than casting genuine real-time shadows, 3D clouds rely on a movable texture laid across the whole level, which fakes the look of clouds casting shadows.

**Example 3D Cloud Shadows**

**To add 3D cloud shadows**

1. In the **Rollup Bar**, under **Terrain**, click **Environment**.

1. Under **CloudShadows**, click **Cloud shadow texture** and the folder icon.

1. Within **Preview**, pick an asset.

1. Drag the shadow to wherever you want it in your level.

1. Under **CloudShadows**, tune these parameters:
   + **Cloud shadow speed** – Controls how fast shadows travel across the terrain.
   + **Cloud shadow tiling** – Controls the tiling multiplier applied to the shadow texture.
   + **Cloud shadow brightness** – Controls how bright the shadow is.
   + **Cloud shadow invert** – Turns on inversion of the cloud shadow texture.
