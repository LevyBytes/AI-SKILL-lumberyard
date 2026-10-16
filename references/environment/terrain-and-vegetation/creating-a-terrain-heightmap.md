# Creating a Terrain Heightmap: Creating a Terrain Heightmap

<a id="source-creating-a-terrain-heightmap"></a> <a id="source-creating-a-terrain-heightmap-1"></a>

When building a heightmap in Lumberyard Editor, you start by setting the resolution and grid spacing, which together fix the terrain size. Terrain size comes from multiplying heightmap resolution by meters per texel, and it shouldn't go beyond 4096 x 4096 kilometers.

Meters per texel is the on-grid distance in meters between two neighboring vertices. So a value of two puts a grid point every two meters. Bigger values yield larger terrain, but at the same heightmap resolution it carries less detail.

The images below show a terrain heightmap next to the terrain it produces.

**Example Terrain Heightmap**

Illustration: Create a terrain heightmap in Lumberyard ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-heightmap-create.md)).

**Example Generated Terrain**

Illustration:  ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-heightmap-create.md)).

For the best-quality terrain heightmap in a 2K world, use these settings:
+ 2K heightmap
+ 2K splatmaps

Because the splat weighting is computed and stored in the terrain mesh, keep the splatmaps at the same resolution as the terrain heightmap.
+ 4K – 16K megaterrain color map

**To create a heightmap using the Terrain Editor**

1. From Lumberyard Editor, click **File**, **New.**

1. In **New Level**, type a file name and directory location for the heightmap file.

1. Pick the **Heightmap Resolution** and **Meters per Texel** values you want, then click **OK**.

1. In the editor menu, click **Game**, **Terrain**, **Edit Terrain**.

1. In Terrain Editor, click **Tools**, **Generate Terrain**.

1. In **Generation**, tune the parameter values below however you need.
**Feature Size**
Governs how much land is generated.
**Bumpiness/Noise (Fade)**
Governs how bumpy or deformed the surface gets.
**Slope Detail (Passes)**
Governs how many times the effect is applied.
**Seed (Random Base)**
Governs how much random variation the heightmap carries.
**Slope Smoothing (Blur Passes)**
Sets how many times smoothing runs over the noise filter.
**Cover (Exp. Substract)**

**Sharpness (Exp. Base)**
Governs how sharp the surface is.
**Sharpness (Freq. Step)**
Governs how many times the sharpness filter runs over the surface.
