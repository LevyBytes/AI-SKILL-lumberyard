# Voxel\-based Global Illumination \(SVOGI\): Voxel GI Parameters, Debugging, Current Limits

<a id="source-voxel-gi-parameters"></a> <a id="source-debugging"></a> <a id="source-current-limits"></a>

Every parameter here applies globally to a whole level. Ordinary ambient lights are your tool for modulating or tinting indirect light intensity in specific spots.

For global illumination, the sun, the seven biggest static lights in the scene, and the eight dynamic lights nearest the camera are what get used.

**To enable voxel global illumination**

1. From Lumberyard Editor, choose **Tools**, **Terrain Tool**, **Environment**.

1. Within the **Environment** panel, under **Total_Illumination_v2**, tune the following settings however you need.
****
[[See the AWS documentation website for more details]]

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
