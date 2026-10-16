# Shader Cache and Generation

<a id="source-shader-cache-and-generation-generating-shader-combinations-hot-reloading-of-shaders-developing-a-custom-shader-"></a> <a id="source-overview"></a> <a id="source-shader-cache-and-generation"></a> <a id="source-shader-cache-and-generation-1"></a> <a id="source-shader-cache"></a> <a id="source-shadercachepak-file-generation"></a> <a id="source-shadercachegenexe"></a> <a id="source-packing-the-shader-cache-as-part-of-the-release-build"></a> <a id="source-packing-the-shader-cache-using-a-batch-file"></a>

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
