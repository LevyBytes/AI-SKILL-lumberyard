# Fixing Tessellation Seams

<a id="source-fixing-tessellation-seams-tessellation-setting-tessellation-parameters-working-with-gloss-maps-"></a> <a id="source-overview"></a> <a id="source-fixing-tessellation-seams"></a> <a id="source-fixing-tessellation-seams-1"></a> <a id="source-border-seams"></a> <a id="source-uv-seams"></a>

Tessellation can bring out two kinds of seams or cracks.

### Border Seams

Border seams show up where different meshes sit close together, or where a mesh built from sub-meshes produces ugly cracks because its parts use different materials with different displacement (or even the same displacement maps with slightly different UV mapping).

Fixing them means either placing meshes with care or fading out the displacement by editing the displacement map as needed.

### UV Seams

UV seams appear where two neighboring triangles share an edge yet rely on separate vertices with different UVs. That shared edge ends up displaced differently on each side because each samples a different spot in the displacement map. Even minute UV differences can yield visible seams. Lumberyard corrects this on its own when there's no tiling; otherwise, you'll need to adjust the UV mapping to conceal the artifacts where you can.

Phong tessellation and PN Triangle tessellation avoid UV seams entirely, since neither one uses UV mapping.
