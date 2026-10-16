# Shader Rendering System: Shader Rendering System

<a id="source-shader-rendering-system"></a> <a id="source-shader-rendering-system-1"></a>

The shaders in Lumberyard follow physically-based rendering (PBR), modeling the way light strikes objects through genuine physical laws and material properties. As a result, materials stay believable as the lighting around them changes. Even a rough sense of how light behaves against real objects pays off when you sit down to build materials.

Every shader carries its own set of shader parameters (**Shader Params**) and generation parameters (**Shader Generation Params**). Certain shader parameters only become visible once a related shader generation parameter has been enabled, and the same applies to some texture map slots (file paths) under **Texture Maps**. For a full list of shaders, see [Shader Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-intro.md).

For shader rendering, materials fall into two groups: metals — iron, gold, copper and the like — and non-metals, among them glass, skin, wood, stone, and plastic. The two groups differ in how they handle diffuse and specular reflectance.

**Shading Metallic Materials** - Since metal bounces back all visible light, it exhibits specular reflectance. Each metal has its own specular color, and that value should stay above sRGB 180. With no diffuse reflection to speak of, a metal's diffuse color is black — the exception being rusty metal, which wants a bit of diffuse color.

**Shading Nonmetallic Materials** - Non-metals work the other way: they reflect diffusely while adding faint, monochromatic (gray) specular reflections. As specular, the typical non-metal returns somewhere between 2% and 5% of the light. Most non-metal materials sit in the sRGB range of 40 to 60 and ought never to exceed 80. A clean, solid diffuse map is a must for non-metals.

Given how little it varies, one constant specular color will usually do the job in place of a full specular texture map.

**Shading Mixed Metal and Nonmetal Materials** - When a material mixes metal and non-metal, it calls for a specular map, because metal's specular color far outshines non-metal's. With a specular map in play, set the specular color to white (255/255/255); the engine multiplies it against the map's values, and any darker value would drag the map's physical readings down.

**To access a shader**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Within the left tree pane, pick a material to work with.

1. Under **Material Settings**, **Shader**, make a selection.

1. Find the shader-specific parameters under **Shader Params** and the related **Shader Generation Params**.

**Topics**
+ [Image-Based Lighting](../lighting-and-shadows/image-based-lighting.md)
+ [Environment Probes and Cubemaps](../lighting-and-shadows/environment-probes-and-cubemaps.md)
+ [Height Map Ambient Occlusion](../materials-and-textures/height-map-ambient-occlusion.md)
+ [Developing a Custom Shader](developing-a-custom-shader.md)
