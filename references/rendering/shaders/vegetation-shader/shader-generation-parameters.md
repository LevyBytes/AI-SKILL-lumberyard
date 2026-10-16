# Vegetation Shader: Shader Generation Parameters

<a id="source-shader-generation-parameters"></a>

**Leaves**
Turns on leaf shading and leaf animation. Because this drives Lumberyard into much more complex and costly shading, switch it on only when rendering leaves.

**Grass**
Turns on cheap, simple grass rendering. Specular and normal map settings are effectively off, leaving only diffuse shading.

**Detail bending**
Turns on detail bending to simulate wind across vegetation objects. Use it only for leaves and grass, and remember to paint the required vertex colors.

**Detail mapping**
Turns on detail mapping.

**Blendlayer**
Turns on a normal-mapped diffuse layer blended over the base material.

**Displacement mapping**
Turns on displacement mapping. Needs a height map (_displ format).

**Phong tessellation**
Turns on a rough approximation of smooth surface subdivision.

**PN triangles tessellation**
Turns on a rough approximation of smooth surface subdivision.


Prerequisites: [owning Vegetation Shader context](shader-parameters.md).
