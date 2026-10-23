# Voxel\-based Global Illumination \(SVOGI\): Voxel GI Parameters, Debugging, Current Limits

<a id="source-voxel-gi-parameters"></a> <a id="source-debugging"></a> <a id="source-current-limits"></a>

Every parameter here applies globally to a whole level. Ordinary ambient lights are your tool for modulating or tinting indirect light intensity in specific spots.

For global illumination, the sun, the seven biggest static lights in the scene, and the eight dynamic lights nearest the camera are what get used.

**To enable voxel global illumination**

1. From Lumberyard Editor, choose **Tools**, **Terrain Tool**, **Environment**.

1. Within the **Environment** panel, under **Total_Illumination_v2**, tune the following settings however you need.

   | Parameter | Description |
   | --- | --- |
   | Active | Turns voxel GI on for the level. |
   | Integration mode | `0`, `1` or `2`: 0 is AO plus sun bounce, 1 is diffuse GI (experimental), 2 is full GI (experimental). See Integration Modes. |
   | Number of bounces | Most indirect bounces allowed. The first indirect bounce is fully dynamic; later bounces are cached in the SVO and stay mostly static. |
   | Diffuse cone width | Width of the diffuse cone. Wider cones run faster but can over-occlude and leak more light. |
   | Cone max length | Longest tracing ray, in meters; shorter rays run faster. |
   | Use light probes | In integration mode 0, enabling it multiplies environment probe lighting by GI, and disabling it replaces the probes' diffuse contribution with GI. In modes 1 and 2, enabling it takes sky light from the global environment probe instead of the **Time Of Day** fog color. |
   | Injection multiplier | Scales light injection, which sets how intense bounce light is. |
   | Ambient offset red | Amount of red in the environment; higher values add red to the level. |
   | Ambient offset green | Amount of green in the environment; higher values add green. |
   | Ambient offset blue | Amount of blue in the environment; higher values add blue. |
   | Ambient offset bias | Strength of the environment light; higher values brighten the environment. |
   | Saturation | Color saturation of propagated light. |
   | SSAO amount | While GI is active, scales down the amount and radius of screen space ambient occlusion (SSAO) or screen space directional occlusion (SSDO). |

1. (Optional) Apply the **Voxel Coverage** advanced parameter on a per-material basis:

1. Click **Tools**, **Material Editor**.

1. Pick your material.

1. Under **Advanced**, change the **Voxel Coverage** parameter to govern how transparent each material's voxels are and to hand-correct overoccluded spots. Its default is 1.
**Note**
This parameter only does anything while voxel global illumination is turned on.

### Debugging

To help track down voxel GI problems, these console variables come in handy:
+ `r_ShowRenderTarget svo_fin` – Displays the output of the voxel GI system.
+ `r_profiler 1 | 2` – Retrieves GPU profiling information.
+ `svoToggleShowVoxels` – Shows voxellation of the scene, which shows which voxels are on CPU memory and which are on GPU memory.
+ `svoReset` – Performs hard reset of the system and recomputes all values.

**Important**
Steer clear of the `e_svoTI_*` console variables (such as `e_svoTI_IntegrationMode`) for setting up the voxel GI system. Whatever you change for them in the configuration file gets clobbered by the per-level environment settings file. Configure your settings in the [**Total Illumination**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-svogi.md#rendering-graphics-svogi-params) pane within Lumberyard Editor instead.

### Current Limits

The voxel GI system comes with these limitations:
+  Rather than spotting light edits on its own, the GI code keeps refreshing nonstop to pick up lighting changes. That can leave a lag between a light changing and the GI catching up.
+ Proper casting of large-scale ambient occlusion and indirect shadows happens only from static geometry.
+ On certain forward-rendering components — particles or water, say — voxel GI simply doesn't work.
+ You might spot artifacts such as ghosting, aliasing, light leaking, and noise.
+ Occlusion and secondary shadows aren't cast by procedural or merged vegetation.
+ Move a camera somewhere new and occlusion can take a few seconds to settle in.
+ Correct bounced light comes only from objects and materials that have shadow map casting turned on.
+ Where dynamic objects are concerned, indirect light bounce works only close to voxelized static geometry.
+ Expect bounce light to lag by a frame or two.
+ Turning on the `r_Supersampling=2` console variable can hurt how the voxel GI looks. Halving the **LowSpecMode** value brings the look back. **Temporal AA** through `r_AntialiasingMode 2/3` behaves properly too.


Prerequisites: [owning Voxel\-based Global Illumination \(SVOGI\) context](integration-modes.md).
