# Developing a Custom Shader: Developing a Custom Shader

<a id="source-developing-a-custom-shader"></a> <a id="source-developing-a-custom-shader-1"></a>

Shaders generate most of the visual effects in Lumberyard, drawing on a range of standard and advanced lighting models such as Blinn, Cook-Torrance, Oren-Naye, Kajiya-Kay, plus some custom ones.

Two kinds of shaders are in play: lighting shaders that respond to scene illumination, and regular shaders that compute no lighting and serve post-processing effects. Every lighting shader shares a common structure and works through a unified shading interface. Always route through that interface to keep the lighting pipeline used correctly, cut down on duplicated code, and spare yourself a lot of work.

Combining a lot of shader features spawns many permutations, and Lumberyard handles them through an ubershader system that leans on compile-time defines. As for the shader format, it sits close to High-Level Shader Language (HLSL), DirectX FX, and CgFX.

Optimizing shaders is expert work — a programming discipline in its own right — because the code is often performance-critical and tied to specific platforms.

Reaching for a text editor is the simplest path to creating new shaders.

**To create a new shader**

1. With a text editor, copy an existing `.ext` extension file together with its associated `.cfx` effect file.

1. In the `lumberyard_version/dev/Editor/Materials/ShaderList.xml` file, add an entry for the shader's file name.

1. Restart the **Material Editor**, at which point the new shader becomes available for you to assign to a material.

**Topics**
+ [Shader Development Best Practices](shader-development-best-practices.md)
+ [Shader Rendering Pipeline](shader-rendering-pipeline.md)
+ [Hot Reloading of Shaders](hot-reloading-of-shaders.md)
+ [Remote Shader Compiler](remote-shader-compiler/running-the-remote-shader-compiler.md)
+ [Generating Shader Combinations](generating-shader-combinations.md)
