# Shader Cache And Generation, Generating Shader Combinations, Hot Reloading Of Shaders, Developing A Custom Shader ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Shader Cache and Generation; Generating Shader Combinations; Hot Reloading of Shaders; Developing a Custom Shader; Shader Rendering Pipeline.

## Shader Cache and Generation

### Shader Cache and Generation

This section covers the shader cache along with how to generate shader cache `.pak` files.

### Shader Cache

A parsed-and-precompiled set of shaders is held in the shader cache. Because the shader code carries many definitions, the number of distinct shaders Lumberyard can produce is enormous. Compiling shaders on demand at run time works only on the PC, and that on-demand compiling can stall gameplay and consume extra memory. To trim that overhead, every shader combination a game needs is parsed, compiled, and saved into the shader cache.

These are the files the shader cache typically refers to:
+ `Shaders.pak` – Holds the shader source files — everything under the `lumberyard_version\dev\Engine\Shaders\` directory apart from `EngineAssets`.
**Note**
For the final shipped version you can strip the actual shader source code (`*.cfi` and `*.cfx`) out of this file; it's no longer needed once valid binary shaders exist and are available.
+ `ShadersBin.pak` – Holds the binary-parsed shader information derived from the shader source code.
+ `ShaderCache.pak` – Holds compiled shaders for every possible combination that has been sent to the remote shader compiler.
+ `ShaderCacheStartup.pak` – Holds a small slice of the shader cache used while the game starts. The file is loaded into memory for faster startup but isn't mandatory. It's commonly used to carry the smallest set of shaders needed to display a loading screen, letting the rest of the load proceed.

### ShaderCache.pak File Generation

To produce a `ShaderCache.pak` file you run the `lmbr_pak_shaders.bat` batch script. It in turn fires off `ShaderCacheGen.exe` so that the local cache directory ends up holding each shader the `ShaderList.txt` file names. From there, `lmbr_pak_shaders.bat` bundles up the cache directory's contents into a `ShaderCache.zip` file and then renames that archive `ShaderCache.pak`.

You can grab the `ShaderList_platform.txt` file from one of two places: the remote shader compiler server, or the Lumberyard Editor directory. Inside it is the complete shader list that `ShaderCacheGen.exe` uses when assembling your game's shader combinations.

While Lumberyard Editor is running, individual shaders get created as you view them. Because of that, a remote shader compiler server isn't strictly necessary to test game release mode or to test shader pack generation. All you need is access to the `ShaderList_platform.txt` file that's written into the `lumberyard_version\dev\cache\game_name\platform\user\cache\shaders` directory when Lumberyard Editor runs.

The catch is that only the shaders you actually viewed on your local machine while running Lumberyard Editor end up in the `ShaderList_platform.txt` file. For that reason, using a remote shader compiler server is recommended whenever you can.

**Note**
While you're still in development, running either the game or Lumberyard Editor — at any point ahead of the shaders being bundled into shader cache `.pak` files — drops loose shader files here: `lumberyard_version\Dev\Cache\your_game\platform\user\cache`

The sections that follow walk through the steps for generating `ShaderCache.pak` files:

### ShaderCacheGen.exe

Lumberyard ships `ShaderCacheGen.exe` inside the `lumberyard_version\dev\Bin64` directory, and on macOS it resides in `\BinMac64`. Think of `ShaderCacheGen.exe` as a trimmed Lumberyard game launcher minus the render viewport; it populates the local shader cache directory with every shader named in `ShaderList.txt`.

Starting `ShaderCacheGen.exe` pulls in the `ShaderCacheGen.cfg` file, which holds the shader-building remote compiler's IP address along with its other settings. The executable must reach the remote shader compiler that this config names — and it ignores the IP address and other settings found in the system configuration files.

Any customization of Lumberyard means you have to build Lumberyard and your game with the `all` profile. That argument builds both `ShaderCacheGen.exe` (keeping it current) and the game `.dll` files you need.

Enter the command below that matches your Visual Studio version.

```
lmbr_waf build_win_x64_vs2017_profile -p all --targets=CrySCompileServer
```

If building with the `all` profile isn't something you want to do (or can't do), you can instead build just the `game_and_engine` spec and the `shadercachegen` spec.

Enter the command below that matches your Visual Studio version.

```
lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
lmbr_waf build_win_x64_vs2017_profile -p shadercachegen
```

### Packing the Shader Cache as Part of the Release Build

In a release build, the `ShaderCache.pak` files are emitted by the build process itself. To generate them, `ShaderCacheGen.exe` has to be hooked up to the Remote Shader Compiler — specifically the very Remote Shader Compiler that compiled your game's shaders. While that compiler instance stays up, the build can turn out the `.pak` files the release requires. If for any reason the compiler is offline or out of reach, the build fails right there.

### Packing the Shader Cache Using a Batch File

Running `lmbr_pak_shaders.bat` generates the `ShaderCache.pak` files, depositing them in `lumberyard_version\dev\build\platform\your_game`. First the batch file invokes `ShaderCacheGen.exe`, then it invokes `Tools\PakShaders\pak_shaders.py`.

At a command line, change into the `lumberyard_version\dev` directory, run `lmbr_pak_shaders.bat`, and give it the path to the `ShaderList_platform.txt` file.

**Example**

```
F:\lumberyard_version\dev\lmbr_pak_shaders.bat game_project_name D3D11 pc C:\shader_compiler_server\ShaderList_DX11.txt
```

Once the shader `.pak` files are in hand, relocate them as you see fit. Say you've already produced a release build of the game — you can place them next to its other `.pak` files.

### Packing the Shader Cache Manually

For more elaborate build pipelines, packing the shader cache by hand is an option.

**To pack the shader cache manually**

1. Run `ShaderCacheGen.exe` to build the shader cache so it's ready to pack later.

1. Zip every shader into a `ShaderCache.zip` file, then rename that file to `ShaderCache.pak`.

The `.pak` files differ by platform. The directory mapping below covers the PC platforms:

For the PC platform, copy data out of this directory:

```
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\D3D11\
```

into the destination directory below:

```
shaders\cache\D3D11\
```

Everything from the subfolders listed above should end up in `ShaderCache.pak`.

Only the `*.cfxb` and `*.cfib` files should end up in `ShadersBin.pak`.

`ShaderCacheStartup.pak` should contain the following files:

```
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\lookupdata.bin -> Shadercache\<platform>\lookupdata.bin
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\FixedPipelineEmu* -> Shadercache\<platform>\CGPShader\FixedPipelineEmu*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\Scaleform* -> Shadercache\<platform>\CGPShader\Scaleform*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGPShader\Stereo* -> Shadercache\<platform>\CGPShader\Stereo*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\FixedPipelineEmu* -> Shadercache\<platform>\CGVShader\FixedPipelineEmu*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\Scaleform* -> Shadercache\<platform>\CGVShader\Scaleform*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\CGVShader\Stereo* -> Shadercache\<platform>\CGVShader\Stereo*
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\lookupdata.bin -> Shaders\Cache\<platform>\lookupdata.bin
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\Common.cfib -> Shaders\Cache\<platform>\Common.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\fallback.cfxb -> Shaders\Cache\<platform>\fallback.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\fixedpipelineemu.cfxb -> Shaders\Cache\<platform>\fixedpipelineemu.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXConstantDefs.cfib -> Shaders\Cache\<platform>\FXConstantDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXSamplerDefs.cfib -> Shaders\Cache\<platform>\FXSamplerDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXSetupEnvVars.cfib -> Shaders\Cache\<platform>\FXSetupEnvVars.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\FXStreamDefs.cfib -> Shaders\Cache\<platform>\FXStreamDefs.cfib
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\scaleform.cfxb -> Shaders\Cache\<platform>\scaleform.cfxb
lumberyard_version\dev\cache\your_game\platform\user\shaders\cache\<platform>\stereo.cfxb -> Shaders\Cache\<platform>\stereo.cfxb
```

### Build Platforms

The build platform subfolders shown in the table below live in the `lumberyard_version\dev\Cache\your_game\platform\user\cache\shaders\` directory.

****

| Build Platform | Build Platform Subfolder |
| --- | --- |
| PC, DirectX 11 | \D3D11 |

## Generating Shader Combinations

### Generating Shader Combinations

Confirm that the [Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md) has already been set up correctly before you begin. Everyone playing the game, QA especially, should be able to reach the remote shader compiler. Aim to have everyone working on a given game project point at the same remote shader compiler.

A standard game build should include the shader cache `.pak` files that come out of the shader cache generation phase. Early in a project those files might be entirely absent (since no shader requests have been submitted yet), or the `.pak` files might still be short a great many shaders.

Whenever Lumberyard goes to render an object, it checks whether the compiled shader is on hand. If that shader isn't there, it tries to pull it from the global cache, either by loading it directly or through the streaming engine. Direct loading triggers direct disc access from the render thread, which can produce severe stalls when the streaming thread tries to hit the disc at the same moment.

By default — with shader compiling turned off — Lumberyard streams the shaders out of the global cache. An object stays unrendered while its shader data is still streaming in. You can change this default behavior with the console variable below. Keep in mind that with shader compiling on, shader streaming isn't allowed, so Lumberyard switches off the console variable below on its own:

`r_shadersAsyncActivation = 0`

When a shader is absent from the global cache, a "request line" to record that missing shader goes straight to the remote shader compiler, ensuring the shader is available at the next shader cache generation. This occurs even with shader compiling turned off, but it requires the remote shader compiler to be active.

If no shader compiler is defined, or the shader compiler is turned off, the request line is simply ignored. Testing the remote shader compiler as thoroughly as possible is recommended so you gather as many shader combinations as you can. You can turn off remote shader compiling with the console variable below, which defaults to off in release builds and is otherwise always on:

`r_shadersRemoteCompiler = 0`

You can also turn off the submission of shader request lines:

`r_shadersSubmitRequestLine = 0`

With shader compiling off and the shader missing from the global cache, the object won't render at all. With shader compiling on and the remote shader compiler active, an asynchronous request to compile the shader is dispatched to the remote shader compiler. Should the remote shader compiler be off, the shader compiles locally on the PC platform instead. No other game platform supports local compilation.

You can switch on extra debug information to follow the current shader cache state in game using the console variable below:

`r_displayinfo = 2`

A shader cache info line shows up in the top right of the screen, reporting how many Global Cache Misses (GCM) have turned up so far. It also indicates whether shader compiling is on at the moment.

Every shader cache miss is also written to a text file here: `\Shaders\ShaderCacheMisses.txt`. That information serves only to debug the current shader cache state and should ideally come up empty.

## Hot Reloading of Shaders

### Hot Reloading of Shaders

Lumberyard handles hot reloading of shaders, so the moment you edit and save a shader file it reloads on its own and you can see the outcome right away in a test level.

Hot reloading depends on the shader files being copied to the right locations, plus these requirements:
+ Into the dev\system.cfg file, drop the following lines:

```
   sys_PakPriority=0 
  ```
+ At the Console, enter `r_reloadshaders 1.` You only need this inside the game executable; within Lumberyard Editor a shader reloads on its own whenever you edit it.
+ For Lumberyard, copy the shader files into the `dev\Lumberyard\Shaders` directory.

## Developing a Custom Shader

### Developing a Custom Shader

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
+ [Shader Development Best Practices](material-shaders-custom-development-best-practices.md)
+ [Shader Rendering Pipeline](mat-shaders-custom-dev-pipeline.md)
+ [Hot Reloading of Shaders](mat-shaders-custom-dev-hot-reloading.md)
+ [Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md)
+ [Generating Shader Combinations](mat-shaders-custom-dev-combinations.md)

## Shader Rendering Pipeline

### Shader Rendering Pipeline

Lumberyard runs a fixed rendering pipeline wired up in the renderer code. It is almost entirely deferred, going forward only for hair, eyes, glass, transparencies, and water reflections. Two building blocks come into play: effects, which define parameterized shader code, and materials, which tailor the shader parameters for a particular mesh.

To start, Lumberyard populates the off-screen buffers such as reflection buffers and shadow maps. It then writes the scene depth both to the frame buffer and to a render target. Access to scene depth is crucial for later steps like screen space ambient occlusion or fog rendering. Once the depth is in place, Lumberyard performs the forward lighting. The shadow contributions land in a separate pass on a texture that merges the shadowing results from several light sources (deferred shadowing). Last, translucent objects are rendered back to front.

Whenever Lumberyard goes to render an object, it first checks whether a compiled shader is on hand. If it isn't, Lumberyard tries to load it from the global shader cache. Should the shader be missing from the cache, the rendering thread issues a request to stream it in from disk and blocks until that streaming load finishes. That can cause severe stalls given how comparatively long loading data from disk takes.
