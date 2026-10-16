# Parallax Mapping Best Practices: Parallax Mapping Best Practices

<a id="source-parallax-mapping-best-practices"></a> <a id="source-parallax-mapping-best-practices-1"></a>

Apply the practices below to get the best results when authoring POM or SPOM parallax mapping.

**Content Creation Practices**
+ Store the displacement map in your texture's alpha channel. This map type ignores the RGB values, so you can leave them empty.
+ Apply the suffix _displ. As an example, `road.tif` becomes `road_displ.tif`.
+ Should your project need file names other than the ones listed here, open the Resource Compiler (RC) Open Image tool to define other conventions for Asset Processor to pick up. When a texture skips the _displ suffix, select the **DisplacementMap** preset so the correct `.dds` file gets produced. Height maps convert to A8 textures. When you see no displacement, open the file for preview in the **Material Editor**, and should it not be in A8 format, fix the preset, then save and reload. For non-standard naming, the tool writes an `.exportsetting` file that Asset Processor reads to build the displacement map.
+ Out of the box, Asset Processor picks up the _displ suffix and writes the right metadata into a `.dds` file.

**Game Implementation Practices in Lumberyard**
+ Within Lumberyard Editor, set performance to **High** or **Very High** for the platform you're targeting.

**To set the graphics performance for your target platform**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Performance**.

1. Pick your platform, then pick the performance setting.
+ Over in the **Material Editor**, start by assigning textures to both the **Normal Map** and **Height Map** parameters. After that, under **Shader Generation Params**, turn on the **Parallax occlusion mapping** parameter.
+ POM maps can be assigned to the **Height Map** parameter found under **Texture Maps**.
