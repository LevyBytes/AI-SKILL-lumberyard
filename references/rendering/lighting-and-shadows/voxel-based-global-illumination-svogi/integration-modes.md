# Voxel\-based Global Illumination \(SVOGI\): Voxel\-based Global Illumination \(SVOGI\), Voxel-based Global Illumination (SVOGI), Integration Modes

<a id="source-voxel-based-global-illumination-svogi"></a> <a id="source-voxel-based-global-illumination-svogi-1"></a> <a id="source-integration-modes"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Sparse voxel octree global illumination (SVOGI) — voxel GI for short — is a global illumination approach built on voxel ray tracing. There's no prebaking and no hand-placing of bounce lights or light volumes involved. Treat it as experimental, and expect it to be memory hungry.

These are the effects voxel GI delivers:
+ Dynamic indirect light bounce off static objects and a good many dynamic ones.
+ Large-scale ambient occlusion (AO) plus indirect shadows from static objects such as brushes, terrain, and vegetation.

Each frame, thousands of rays travel through voxels and shadow maps to collect occlusion and indirectional lighting.

Illustration: Example global illumination enabled and disabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-svogi.md)).

Before you can use this feature, [enable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md) the SVOGI gem on your project.

SVOGI also has to be enabled on a per-level basis.

**To enable SVOGI for your level**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Global Preferences**.

1. Inside the **Preferences** window, under **Experimental Features**, pick **Lighting**.

1. Over in the right pane, under **Options**, tick the **Total Illumination** check box.

1. Click **OK**.

### Integration Modes

Voxel GI can be applied through more than one mode.

**Mode 0**
Under mode 0, only opacity gets voxelized. Bounced light is read straight from shadow maps — extended to reflective shadow maps — and no compute shaders come into play.
Mode 0 brings these upsides:
+ Its GPU memory footprint stays tiny, around ~16 MB.
+ The indirect lighting is fully dynamic, so even a moving sun costs you nothing in speed.
+ Indirect lighting can be bounced by dynamic objects.
Mode 0 carries these downsides:
+ The indirect lighting may turn out noisier and lower in quality, particularly where small point lights are concerned.
+ A single bounce is all you get.
+ GI here is limited to diffuse only.
+ For specular highlights, you'll have to fall back on environment probes.

**Modes 1, 2**
Under modes 1 and 2, albedo, normals, and several radiance layers are voxelized alongside opacity. Direct lighting is injected into the voxelization as well, where it spreads through the voxelization and is then sampled in the ray-tracing pass.
Modes 1 and 2 bring these upsides:
+ Several bounces are supported under both. A semi-static light source comes with multibounce support, while a fully dynamic one gets single-bounce support.
+ Traced speculars are available in mode 2.
+ The indirect lighting they yield is higher in quality and smoother.
Modes 1 and 2 carry these downsides:
+ Their GPU memory demand is heavier, at 64 MB or more.
+ A large semi-static multibounce light isn't free to move around, though a moving sun tends to be fine.
+ GI can be received by dynamic objects, but they can't contribute to it.
Should you get a message that the display driver stopped responding and recovered, give this [workaround from Microsoft] a try.
