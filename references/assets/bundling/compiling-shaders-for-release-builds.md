# Compiling Shaders for Release Builds: Compiling Shaders for Release Builds, Generating Shader .pak Files

<a id="source-compiling-shaders-for-release-builds"></a> <a id="source-compiling-shaders-for-release-builds-1"></a> <a id="source-generating-shader-pak-files"></a>

When you build game projects in Lumberyard, the shaders for release builds ought to be compiled and packed into `.pak` files.

**Mobile devices** – Mobile devices don't support runtime shader compilation in release builds. Shaders compile at run time only when you're in profile or debug mode and can reach a [remote shader compiler server](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-shaders-custom-dev-remote-compiler.md). For more information, see the following:
+ [Connect to the Shader Compiler](../../platforms/build-and-deploy-your-project-for-android/connect-to-the-shader-compiler.md)
+ [Creating a Release App](../../platforms/creating-a-release-app/preparing-your-code.md)
+ [Running the Shader Compiler on Amazon EC2](../../platforms/running-the-shader-compiler-on-amazon-ec2/prerequisites.md)

**macOS** – On macOS, the shader compilation pipeline leans on the High-Level Shader Language (HLSL) optimizer. During development, running a game on macOS means hooking up to a shader compiler hosted on either your PC or a macOS box. That compiles, on demand, the slice of shaders your game needs. For more information, see [Building Shaders for macOS Games](../../platforms/building-shaders-for-mac-os-games.md).

**Windows DirectX** – On Windows builds using the DirectX module, runtime shader compilation does work for release builds. Even so, compiling shaders into `.pak` files is strongly advised for performance, since compiling at run time can introduce unwanted frame-rate swings. On top of that, objects relying on run-time-compiled shaders may stay invisible until those shaders finish compiling.

Release builds call for these shader `.pak` files:
+ `Shaders.pak` – Needed only when you intend to support runtime compilation. The source shaders sit in the `lumberyard_version\dev\Engine\Shaders\` directory.
+ `ShaderCache.pak` – Every combination of compiled shaders that Lumberyard draws on.
+ `ShaderCacheStartup.pak` – The compiled shaders consumed during startup.

### Generating Shader .pak Files

To produce shader `.pak` files, reach for these tools:
+ **Shader Compiler** – The shader compiler server produces the `ShaderList.txt` file holding every shader your game uses. This server runs either locally or on a remote PC.

For more information, see [Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/running-the-remote-shader-compiler.md).
+ **`ShaderCacheGen.exe`** – File that fills the local shader cache folder with all the shaders named in the `ShaderList.txt` file.

For more information, see [ShaderCache.pak File Generation](../../rendering/shaders/shader-cache-and-generation/shader-cache.md).
+ **`lmbr_pak_shaders.bat`** – Batch file that generates the `ShaderCache.pak` files.

For more information, see [ShaderCache.pak File Generation](../../rendering/shaders/shader-cache-and-generation/shader-cache.md).
