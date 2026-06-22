# Fixing Tessellation Seams, Tessellation, Setting Tessellation Parameters, Working With Gloss Maps ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Fixing Tessellation Seams; Tessellation; Setting Tessellation Parameters; Working with Gloss Maps; Normal Mapping Best Practices; Using Normals with Gloss Maps; Working with Normal Maps; Parallax Mapping Best Practices; Using Blend Layers for Parallax Mapping; Parallax Mapping; Applying Parallax Occlusion Mapping \(POM\); Applying Silhouette Parallax Occlusion Mapping \(SPOM\); Setting Material Opacity.

## Fixing Tessellation Seams

### Fixing Tessellation Seams

Tessellation can bring out two kinds of seams or cracks.

### Border Seams

Border seams show up where different meshes sit close together, or where a mesh built from sub-meshes produces ugly cracks because its parts use different materials with different displacement (or even the same displacement maps with slightly different UV mapping).

Fixing them means either placing meshes with care or fading out the displacement by editing the displacement map as needed.

### UV Seams

UV seams appear where two neighboring triangles share an edge yet rely on separate vertices with different UVs. That shared edge ends up displaced differently on each side because each samples a different spot in the displacement map. Even minute UV differences can yield visible seams. Lumberyard corrects this on its own when there's no tiling; otherwise, you'll need to adjust the UV mapping to conceal the artifacts where you can.

Phong tessellation and PN Triangle tessellation avoid UV seams entirely, since neither one uses UV mapping.

## Tessellation

### Tessellation

For displacement mapping to work as intended, tessellation has to accompany it; without it there's too little geometry to displace. Tessellation grows the geometry count by splitting polygons into smaller polygons before the displacement happens. The two tessellation methods on offer are Phong and PN triangles.

**Phong tessellation** estimates smoothing from surface normals. Surfaces using Phong tessellation aren't perfectly smooth where patches meet, which can make an object appear inflated.

**PN triangle tessellation** resembles Phong tessellation and runs slower, but delivers a better approximation.

Only the [Illum Shader](shader-ref-illum.md) and [HumanSkin Shader](shader-ref-humanskin.md) support tessellation.

**Topics**
+ [Setting Tessellation Parameters](mat-maps-displacement-tessellation-params.md)
+ [Fixing Tessellation Seams](mat-maps-displacement-tessellation-debug.md)

## Setting Tessellation Parameters

### Setting Tessellation Parameters

Work through this procedure to apply tessellation to an object and assign its parameter values.

**To apply tessellation to an object**

1. In Material Editor, click **Tools**, **Material Editor**.

1. From the left tree, click to choose the asset you want.

1. In the right pane, under **Shader Generation Params**, choose either **Phong tessellation** or **PN triangles tessellation**.

1. Under **Shader Params**, tune the values of the parameters below.

**Tessellation Parameters**

| Parameter | Description |
| --- | --- |
| Tessellation face cull | Sets how aggressively vertices get culled. Since tessellation runs its own face culling, it takes the original (non-tessellated) triangle and tests whether it faces the camera, discarding it if not. This can also serve 2-sided polygon sorting, in which case the **2 Sided** check box must also be selected under **Advanced** in the Material Editor. A problem can crop up when displacement stays visible to the camera: a bump on a rotating cube, for example, lingers in view for a while even after that cube face has turned away from the camera. A value of `0` disables face culling completely, whereas `1` culls everything not facing the camera. |
| Tessellation factor | Sets how dense the mesh triangles are |
| Tessellation factor max | Applied to objects held at a fixed camera distance or range so geometry “popping” artifacts disappear; handy in cutscenes. |
| Tessellation factor min | A value of 1 here keeps the object tessellated at level 1 at all times, even when it sits far from the camera. |

## Working with Gloss Maps

### Working with Gloss Maps

What gloss controls is how rough a surface reads: at the low end the surface looks coarse, while toward the high end it becomes smooth and shiny. That roughness drives both how large and how bright specular highlights appear. As a surface grows smoother and glossier, its specular highlight shrinks in size. To honor energy conservation, that smaller highlight reads brighter at the same time.

Gloss maps carry a lot of weight in physically-based shading. Pairing a gloss map with a normal map is a good habit for most materials, since the combination feeds a great deal of variety into the shading. There's a tight link between gloss and normal maps, because the high-frequency detail packed into a normal map can read as roughness too. The distinction is that gloss captures the material's microscale roughness while the normal map handles macro-scale bumpiness. Treat gloss maps the way you would treat diffuse maps.

You always place the Gloss map in the Alpha channel of the Normal map — that holds true even when a specular map is in use for metals and metal-embedded surfaces.

Compared with the older specular mask, gloss mapping does more: gloss drives not only how bright a highlight is but also its size and how sharp reflections come out.

The build order for textures is gloss maps and normal maps first, then diffuse maps afterward. Keep any lighting information out of the diffuse maps.

Storage for the gloss map is always the alpha channel of the normal map. Pick the **NormalMapWithGlossInAlpha_highQ** preset and the Resource Compiler will tune that alpha-channel gloss map against the normal variance on its own, dialing the gloss down wherever normals get very bumpy. That tuning goes a long way toward cutting down on shimmering and sparkling highlight artifacts.

### Gloss Map Best Practices
+ Build variation into the gloss map — not arbitrary noise, but actual placement of where the object really is rougher or smoother.
+ When an object carries the right physical specular color yet shows no specular highlights over the diffuse, the gloss is probably too low; brighten the gloss map to fix it.
+ Unless the Glossiness value sits at 255, the gloss map won't take effect.
+ Pick a specular color value somewhere from 53 to 61 for non-metals, whichever reads best.
+ Metals (and metal parts embedded in non-metals) call for a dedicated specular texture map, with the gloss map living in the alpha channel of the normal map. That gloss map governs the smoothness, reflectivity, and tightness of the specular highlights. With metals the specular color comes from the specular texture map rather than the shader, and because specular color is physically based, set the Specular color value to 255.

## Normal Mapping Best Practices

### Normal Mapping Best Practices

Follow the practices below while authoring normal maps to land the best results.

Apply these techniques in your content creation tool to pull the best results out of your normal maps:
+ Render normal maps with these swizzle coordinates:
  + +X
  + -Y
  + +Z
+ Keep mipmap-level errors to a minimum by setting UV padding to at least 3 pixels in your DCC tool.
+ Reach for bi-linear interpolation rather than bi-cubic whenever you resize a normal map.
+ After creating mirrored UVs, inspect the seams and confirm the UVs point the same way on both sides.
+ Guard against unexpected lighting problems by confirming none of the following touched the normal map:
  + Bi-cubic filter
  + Sharpening
  + Alpha blending

Altering any of these settings can degrade the values stored in a normal map.
+ Open the normal map in the **Material Editor** and preview it to spot any rendering issues.
+ For naming conventions:
  + Use the suffix _ddna for normal maps that carry a gloss map in the alpha channel. As an example, `road.tif` becomes `road_ddna.tif`.
  + Use the suffix _ddn for normal maps with no gloss map in the alpha channel. As an example, `road.tif` becomes `road_ddn.tif`.

## Using Normals with Gloss Maps

### Using Normals with Gloss Maps

For most materials it pays to author a gloss map alongside a normal map, because together they pour a lot of variety into the shading. Gloss and normal maps are closely coupled: a normal map's high-frequency detail can itself register as roughness. Where they differ is scale — gloss describes the material's microscale roughness, whereas the normal map carries macro-scale bumpiness. Handle gloss maps just as you handle diffuse maps.

The Gloss map's home is always the Normal map's Alpha channel, and that stays true even where a specular map drives metals and metal-embedded surfaces.

Choose the **NormalMapWithGlossInAlpha_highQ** preset, and the Resource Compiler automatically tunes that alpha-stored gloss against the normal variance, lowering gloss anywhere the normals turn very bumpy. That adjustment does a great deal to suppress shimmering and sparkling highlight artifacts.

Lumberyard works with DDNA textures — plain DDN textures augmented by a Gloss map sitting in the normal map's alpha channel. For the Resource Compiler to read such a texture correctly, name its file with the `_ddna.dds` suffix rather than `_ddn.dds`.

## Working with Normal Maps

### Working with Normal Maps

Normal maps, which are one kind of bump map, are what sell the illusion of added depth and detail on objects. Both bump maps and normal maps layer in detail without raising the polygon count, which lets them "fake" depth and features like wrinkles, scratches, and beveled edges. Where displacement mapping changes the surface itself, normal maps only affect shading — the surface still reads as flat when you view it at an angle.

A bump map records an intensity standing for the relative height (bump) of pixels as seen from the camera. Classic normal maps go a step further: along with that height they encode the direction of normals in the texture image's RGB values, which makes them more precise than bump maps.

The flavor Lumberyard uses is Tangent Space Normal Mapping, which draws either from a height map or from a high-polygon model. Inside a normal map, each color stands for a particular normal vector — the surface orientation at a point — and with tangent space normal maps that data is expressed relative to the underlying surface.

Because tangent space normal maps don't depend on the underlying geometry, the same texture works on other geometry as well. It snaps to the surface automatically no matter the mirroring, rotation, scale, or translation. Traditional object-space or world-space normal maps only handle the last two of those.

One benefit of tangent space normal maps is that the normals always face outward, so — assuming unit length — you can rebuild the normal's z coordinate from the x and y components. Once the coordinates expand from the 0..1 range into -1..1, the shader derives z with this formula: z = sqrt(1 - x*x + y*y). That lets you store normal maps in two-channel textures at 2 bytes per texel.

**Topics**
+ [Normal Mapping Best Practices](mat-maps-normal-best-practices.md)
+ [Using Normals with Gloss Maps](mat-maps-normal-gloss.md)

## Parallax Mapping Best Practices

### Parallax Mapping Best Practices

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

## Using Blend Layers for Parallax Mapping

### Using Blend Layers for Parallax Mapping

Blend layers are an option for parallax mapping. With either POM or OBM, assign the diffuse and normal map the usual way. As long as the [Applying Parallax Occlusion Mapping (POM)](mat-maps-parallax-pom.md) procedure has been done first, the `_disp` texture loads on its own.

For a second blend layer, the diffuse map drops into the **Custom** texture map slot, the normal map goes into the **[1] Custom** slot, and the height map sits in the **SubSurface** slot.

**To use a blend layer for parallax mapping**

1. Finish the [Applying Parallax Occlusion Mapping (POM)](mat-maps-parallax-pom.md) procedure.

1. Beneath **Shader Generation Params**, enable **Parallax occlusion mapping** and **Blendlayer**.

1. Beneath **Texture Maps**, position the maps like so:

1. Drop the height map into **Second Height Map**.

1. Drop the height map into **Second Diffuse Map**.

1. Drop the height map into **Second Bump Map**.

1. Beneath **Shader Params**, tune the parameter values to taste.

## Parallax Mapping

### Parallax Mapping

Parallax occlusion mapping (POM) extends the older parallax mapping approach by building texture detail that lends an impression of depth. How that depth reads shifts as the viewing angle changes.

Both parallax occlusion mapping (POM) and offset bump mapping (OBM) resemble displacement mapping and tessellation, yet they cost far less to compute. That said, POM doesn't fit every scenario. Reserve POM for high-performance computers and lean on OBM for hardware such as consoles. Enabling POM means you must switch on both shader generation parameters. On any setup that can't handle POM, Lumberyard falls back to OBM automatically.

![[Image NOT FOUND]]

**Topics**
+ [Parallax Mapping Best Practices](mat-maps-parallax-best-practices.md)
+ [Applying Parallax Occlusion Mapping (POM)](mat-maps-parallax-pom.md)
+ [Applying Silhouette Parallax Occlusion Mapping (SPOM)](mat-maps-parallax-spom.md)
+ [Using Blend Layers for Parallax Mapping](mat-maps-parallax-blending.md)

## Applying Parallax Occlusion Mapping \(POM\)

### Applying Parallax Occlusion Mapping (POM)

Work through the procedure below to apply POM.

**To apply Parallax Occlusion Mapping**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Within the left tree, pick the asset you want.

1. In the right pane, under **Shader Generation Params**, enable **Offset bump mapping** and **Parallax occlusion mapping**.

1. Under **Shader Params**, tune the values of the parameters below.

1. **Height bias** – Shifts the plane on which the displacement gets applied. Doing so closes gaps in meshes and stops objects from displacing other objects positioned above them.

1. **POM Displacement** – Controls the POM depth. Raising the value deepens the effect.

1. **Self shadow strength** – Adjusts how strong the self-shadowing is. A higher value lays down more shadowing.

1. Under **Texture Maps**, fill in the paths to the various textures.

## Applying Silhouette Parallax Occlusion Mapping \(SPOM\)

### Applying Silhouette Parallax Occlusion Mapping (SPOM)

Work through the procedure below to apply SPOM.

**To apply Silhouette Parallax Occlusion Mapping**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Within the left tree, pick the asset you want.

1. In the right pane, under **Shader Generation Params**, enable **Parallax occlusion mapping with silhouette**.

1. Under **Shader Params**, tune the values of the parameters below.

1. **Height bias** – Shifts the plane on which the displacement gets applied. Doing so closes gaps in meshes and stops objects from displacing other objects positioned above them.

1. **Self shadow strength** – Adjusts how strong the self-shadowing is. A higher value lays down more shadowing.

1. **Silhouette POM Displacement** – Controls the SPOM depth. Raising the value deepens the effect.

1. Under **Texture Maps**, fill in the paths to the various textures.

## Setting Material Opacity

### Setting Material Opacity

Opacity describes how transparent an object is. It matters whenever you rely on an alpha channel to drive transparency.

**To set opacity for a material**

1. From Lumberyard Editor, choose **Tools**, **Material Editor**.

1. Within the **Material Editor**, locate your asset by searching or browsing, then select it.

1. The opacity settings let you flip between alpha blend and alpha test modes. With alpha blend mode you can enable soft, semi-transparent opacity; alpha test mode is the faster option and renders a hard black-and-white edge off the alpha map.

Under **Opacity Settings**, you can tune these parameters:
   + **Opacity** – Picks the opacity mode and the material's transparency amount. Use a value from **0** to **99** for alpha blend mode; set it to **100** for alpha test mode.
****
[[See the AWS documentation website for more details]]
   + **Alpha Test** – Pushes the alpha edge toward black or white. A value under **50** biases it to the alpha map's white; a value over **50** biases it to the alpha map's black.
****
[[See the AWS documentation website for more details]]
   + **Additive** – Turn this on to add the material color onto the background color, which brightens the object's color.
