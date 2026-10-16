# Adding Ocean Wind: Adding Ocean Wind

<a id="source-adding-ocean-wind"></a> <a id="source-adding-ocean-wind-1"></a>

****

| --- |
| This topic references tools and features that are legacy. To work with legacy tools in Lumberyard Editor, turn the CryEntity Removal gem off by way of the Project Configurator or the command line. Additional information on legacy features lives in the Lumberyard Legacy Reference. |

You can recreate realistic wind and wave behavior on the ocean in your level.

**To set ocean wind parameters**

1. From Lumberyard Editor, open **Tools**, **Rollup Bar**.

1. In the **Rollup Bar**, on the **Terrain** tab, under **Terrain**, click **Environment**.

1. Under **OceanAnimation**, set these parameters:
   + **Wind Direction** – Gives the direction, in radians, that pushes the water texture crawl. Valid values: 0.0 to 6.28.
   + **Wind Speed** – Gives how often the water texture crawl refreshes.
   + **Wave Frequency** – Sets wave frequency. Lower values yield fewer, longer waves (deep ocean depth); higher values yield more, shorter waves (shallow ocean depth).
   + **Wave Height** – Sets wave height in meters through vertex displacement.
