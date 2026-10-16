# Remote Shader Compiler: Shader Cache Lists, Game Development Configuration, Creating Paks for Server Assets, [ Before ]

<a id="source-shader-cache-lists"></a> <a id="source-game-development-configuration"></a> <a id="source-creating-paks-for-server-assets"></a> <a id="source--before-"></a>

The remote shader compiler keeps a set of text files covering every combination the game has requested so far. These files matter because the shader `.pak` files can't be generated without them.

The shader cache list files live in these directories:
+ PC – `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile\Cache\project_name\platform-compiler-shader_language`
+ Mac – `lumberyard_version\dev\Tools\CrySCompileServer\osx\profile\Cache\project_name\platform-compiler-shader_language`

Where:
+ *platform* = `PC`, `Mac`, `iOS`, or `Android`
+ *compiler* = `D3D11_FXC`, `GLSL_HLSL`, `METAL_HLSLcc`, or `METAL_LLVM_DXC`
+ *shader_language* = `D3D11`, `GL_4`, `GLES3_1`, `GLES3_0`, or `METAL`

Requests reach the remote shader compiler from the game either while you're actually playing or while a level loads — and this holds true even with remote shader compiling switched off. The point is to capture every shader combination there is, so that whatever the shader cache generation phase produces ends up as complete as it possibly can.

Lumberyard generates shaders locally too. Those text files carry the name `ShaderList_platform.txt` (for example, `ShaderList_DX11.txt`). You'll find them in the `lumberyard_version\dev\cache\project_name\pc\user\cache\shaders` directory.

### Game Development Configuration

Running a remote shader compiler server can boost performance, since it caches the results and hands them to team members instead of recompiling shaders every time. On top of that, the server records every shader used by everyone, which is handy when you want a release build that bundles all shaders.

The parameters below go into Lumberyard's root-directory `system_platform_shader_version.cfg` file — for example `system_android_es3.cfg` or `system_windows_pc.cfg`.

****

| Console Variables | Description |
| --- | --- |
| r_ShadersUseLLVMDirectXCompiler=1 | Switches on the shader compiler that produces metal shaders on Windows and Mac. |
| r_ShadersRemoteCompiler=1 | Controls whether the game turns the remote shader compiler on or off.  Set to `0`, Lumberyard skips remote shader compilation and compiles local shaders instead. |
| r_ShaderCompilerServer=IPv4_of_PC_running_the_RemoteShaderCompiler | Names the remote shader compiler location. With the remote shader compiler enabled, the game requires that location. |
| r_ShaderCompilerServer=localhost | When you're on a PC, this console variable points the remote shader compiler at the local machine. |
| r_ShaderCompilerServer=10.0.0.10;10.0.0.11 | Names more than one remote shader compiler. Split multiple IP addresses with semicolons.  You can't substitute the server's network name for the IP address, because name resolving doesn't happen. |
| r_ShaderCompilerPort=portnumber | Should the server run on a custom port that you set in the `config.ini` file, point this console variable at that same port number. |
| r_shaderssubmitrequestline=0 | Turns off submit request lines to the remote shader compiler. This console variable comes in handy while you're experimenting with shaders and don't want those combinations added to the shader cache. |
| r_AssetProcessorShaderCompiler=1 | Asset Processor can proxy remote requests to the shader compiler server when a device can't reach that server directly. For that case, set r_AssetProcessorShaderCompiler=1. From then on, any request the game would have sent straight to the shader compiler server instead goes to Asset Processor (which can run over a USB connection too), and Asset Processor relays it onward to the shader compiler server. |
| r_shadersAsyncCompiling=3 | Lets shaders stream asynchronously and keeps the game from freezing while it waits for shaders to compile. |
| r_ShadersAsyncActivation=1 | Lets shaders stream asynchronously. Set to `0` to stop the shaders from streaming asynchronously. |

### Creating Paks for Server Assets

Use `RC.exe` to build a pak file holding server assets only. You produce those assets with the command below:

```
AssetProcessorBatch.exe /gamefolder=my_game /platforms=server /server)
```

You can adjust `RC.exe` to pull assets from the `lumberyard_version\dev\cache\MyGame\server` directory rather than using the PC client assets.

**Example**

Illustration: Specify the server directory instead of the PC directory. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-shaders-custom-dev-remote-compiler.md)).

**To create paks for server assets**

1. Change into the `lumberyard_version\dev\Bin64vc141\rc` directory.

1. Using a text editor, open the `RCJob_Generic_MakePaks.xml` file.

1. Duplicate the file and name the copy `RCJob_Generic_MakePaks_Server.xml`.

1. Edit it so that `src` points at your server assets rather than the PC client assets.

------
#### [ Before ]

```
    # <DefaultProperties
   
       p="pc"
       game="samplesproject"
       src="cache\${game}\${p}"
       trg="${game}_${p}_paks"
       />
```

------

Prerequisites: [owning Remote Shader Compiler context](running-the-remote-shader-compiler.md).
