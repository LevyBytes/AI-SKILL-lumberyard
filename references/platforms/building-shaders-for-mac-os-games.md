# Building Shaders for macOS Games: Building Shaders for macOS Games

<a id="source-building-shaders-for-macos-games"></a> <a id="source-building-shaders-for-macos-games-1"></a>

This feature is in preview release and is subject to change.

To reach high-quality, realistic graphics, Lumberyard relies on a flexible shader system. Since shader compilation hinges on the Windows-only HLSL optimizer, you have to connect to a shader compiler on your PC whenever you run a game on macOS during development. That compiles, on demand, the subset of shaders your game requires.

**Note**
Put your PC and macOS computer on the same network, and open any firewalls so traffic can pass through port 61453.

When a fresh shader needs compiling, the game pauses while the binary shader permutation builds on your PC and is returned to your macOS computer. After that round trip, the shader is cached locally. At release time, you have to pack and ship every cached binary shader.

An allow list lets you name the IP addresses permitted to reach your remote shader compiler. For information, see [Creating an allow list for the Remote Shader Compiler](../rendering/shaders/remote-shader-compiler/configuration.md).

**To build the shader compiler (if not already done)**

1. On the PC, open a command line window and go to the `lumberyard_version\dev` directory.

1. Type the build command matching your Visual Studio version:

```
lmbr_waf build_win_x64_vs2017_profile -p all --targets=CrySCompileServer
```

**To run the shader compiler on your PC**

1. Go to the `lumberyard_version\dev` directory.

1. Open the `system_osx_osx_gx.cfg` file and change the **localhost** entry for `r_ShaderCompilerServer` to the IP address of the PC that will host the shader compiler.

1. Start Asset Processor if it isn't already running.

1. Confirm the `cache` folder is shared between your PC and Mac by inspecting the matching cache file (found in the `lumberyard_version\dev\cache\SamplesProject\ios\system_osx_osx_gx.cfg` directory).
