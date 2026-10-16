# Setting Tessellation Parameters: Setting Tessellation Parameters

<a id="source-setting-tessellation-parameters"></a> <a id="source-setting-tessellation-parameters-1"></a>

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
