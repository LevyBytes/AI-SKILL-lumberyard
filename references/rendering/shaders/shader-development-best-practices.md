# Shader Development Best Practices: Shader Development Best Practices

<a id="source-shader-development-best-practices"></a> <a id="source-shader-development-best-practices-1"></a>

Shaders give modern games the flexibility behind their rendering effects. So you don't have to juggle many shader permutations yourself, the shader compiler builds them for you as it parses the code, keeping that complexity out of sight. The trade-off is that this work demands high memory throughput and lengthy compile times.

Keep these guidelines and best practices in mind when authoring a custom shader for Lumberyard:
+ Check whether an existing shader can be reused or parameterized before you author a brand-new one.
+ Precompute whatever you can. Stash the results in textures or in the vertex shader and feed them through to vertex interpolators.
+ For performance, hold back on sincos (8 ALU), normalize (3 ALU), pow (3–9 ALU), divisions (3 ALU), and smoothstep, since each carries a steep execution cost.
+ Cram as much data as you can into each texture instead of issuing several texture lookups, which run expensively on consoles and older hardware.
+ Shader code compiles according to permutation flags drawn from sources such as material and runtime flags. Those flags are declared in these files:
  + `runtime.ext` – Holds every runtime flag that all shaders can share. Reviewing it helps you grasp how to add flags and how to wire a newly added shader into an existing runtime flag it needs.
  + `shader_name.ext`– These files declare the shader-specific flags surfaced in the **Material Editor**.
+ A large flag count breeds many shader permutations. You'll get the best results by keeping the number of flags fairly low.

**Compiling Shaders in Debug Mode**
When debugging shaders in tools like RenderDoc, Nsight, or Pix, switching on shader debug information matters. Shaders ship optimized by default and withhold debug information that might help you. The `r_ShadersDebug` console variable turns that information on when you need it.

**To enable shader debug compiler options**

1. For a clean compile, deleting your `lumberyard_version\dev\Cache\your_game\platform_type\user\cache\shaders` directory first is recommended.

1. Using a text editor, open the `lumberyard_version\dev\system_windows_pc.cfg` file.

1. Append the console variable below to that file.

```
   r_ShadersDebug=3
```

That console variable adjusts the DX11 compile flags so optimizations switch off (`/Od`) and debugging information switches on (`/Zi`).

1. Save the file. Lumberyard will automatically compile new shaders.
Although certain console variables can be tweaked at runtime, adding this one to the `system_windows_pc.cfg` file is recommended. See [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md) for more.
