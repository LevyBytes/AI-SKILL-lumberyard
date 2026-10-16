# Tessellation: Tessellation

<a id="source-tessellation"></a> <a id="source-tessellation-1"></a>

For displacement mapping to work as intended, tessellation has to accompany it; without it there's too little geometry to displace. Tessellation grows the geometry count by splitting polygons into smaller polygons before the displacement happens. The two tessellation methods on offer are Phong and PN triangles.

**Phong tessellation** estimates smoothing from surface normals. Surfaces using Phong tessellation aren't perfectly smooth where patches meet, which can make an object appear inflated.

**PN triangle tessellation** resembles Phong tessellation and runs slower, but delivers a better approximation.

Only the [Illum Shader](../shaders/illum-shader/shader-parameters.md) and [HumanSkin Shader](../shaders/human-skin-shader.md) support tessellation.

**Topics**
+ [Setting Tessellation Parameters](setting-tessellation-parameters.md)
+ [Fixing Tessellation Seams](fixing-tessellation-seams.md)
