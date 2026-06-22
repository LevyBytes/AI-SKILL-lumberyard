# Remote Shader Compiler, Environment Probes And Cubemaps, Height Map Ambient Occlusion, Image Based Lighting ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Remote Shader Compiler; Environment Probes and Cubemaps; Height Map Ambient Occlusion; Image\-Based Lighting; Shader Rendering System.

## Remote Shader Compiler

### Remote Shader Compiler

Lumberyard's remote shader compiler application is a convenient way to compile shaders during development. The shader compiler can live on a PC or Mac sitting on your local network server, reachable over TCP. A Lumberyard machine hands its shader source file to that server, which compiles the file and ships the result back. A remote shader compiler is required by almost every renderer; the lone exception is DX11 on a PC, where running one is optional for local development.

What the remote shader compiler does is record every shader combination the game has asked for up to now. During development, the recommended setup is a remote shader compiler server that every designer, developer, and tester points at while the game is being built. Doing so accumulates a comprehensive shader list (`ShaderList.txt`), from which you generate the shaders and pack them into `.pak` files for the game.

Should you prefer it, the shader compiler can instead run locally on a PC rather than as a central remote shader compile server.

Lumberyard also produces a `ShaderList.txt` of its own, capturing each shader combination requested on that particular Lumberyard instance. For a release, that local `ShaderList.txt` covers shader generation as long as the whole game was built on one Lumberyard instance. If instead a team spreads across many levels or a very large map, leaning solely on the file-system copy of `ShaderList.txt` risks leaving some shaders out.

From a PC, the remote shader compiler can produce shaders for Lumberyard on the systems listed here. The options shown next to each system are explained under [Game Development Configuration](#mat-shaders-custom-dev-remote-compiler-game).
+ PC (DX11) with `r_ShadersRemoteCompiler=1`
+ Consoles
+ Android OpenGL ES 3.1 mobile device with `r_ShadersUseLLVMDirectXCompiler=0`
+ Android OpenGL ES 3.0 mobile device with `r_ShadersUseLLVMDirectXCompiler=0`
+ Mac with `r_ShadersUseLLVMDirectXCompiler=0`
+ Mac with `r_ShadersUseLLVMDirectXCompiler=1`
+ iOS mobile device with `r_ShadersUseLLVMDirectXCompiler=0`
+ iOS mobile device with `r_ShadersUseLLVMDirectXCompiler=1`

From a Mac, the compiler covers Lumberyard on these targets:
+ Mac with `r_ShadersUseLLVMDirectXCompiler=1`
+ iOS mobile device with `r_ShadersUseLLVMDirectXCompiler=1`

**Important**
Keep the server or computer hosting the remote shader compiler in a controlled environment that limits incoming network requests to authorized, trusted users or devices only. Never run the remote shader compiler with elevated root, admin, or super-user privileges.

**Topics**
+ [Running the Remote Shader Compiler](#mat-shaders-custom-dev-remote-compiler-launch)
+ [Location of Specific Shader Compilers](#mat-shaders-custom-dev-remote-compiler-platform)
+ [Shader Cache Lists](#mat-shaders-custom-dev-remote-compiler-lists)
+ [Game Development Configuration](#mat-shaders-custom-dev-remote-compiler-game)
+ [Creating Paks for Server Assets](#create-paks-for-server-assets)

### Running the Remote Shader Compiler

The remote shader compiler, **CrySCompileServer**, can be found in these directories:
+ PC – `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile\`
+ Mac – `lumberyard_version\dev\Tools\CrySCompileServer\osx\profile\`

A [configuration file](#mat-shaders-custom-dev-remote-compiler-config) is also on hand for setting the TCP port the server application listens on.

You can start the remote shader compiler by launching `CrySCompileServer.exe` by hand. More often, though, it makes sense to register it as a service so it always comes up with the operating system.

Since shader requests run in parallel, you might see noticeable lag picking up shaders at runtime.

### Remote Shader Compiler Configuration

Configuring the remote shader compiler means creating or editing the `config.ini` file, which sits in these directories:
+ PC: `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile`
+ Mac: `lumberyard_version\dev\Tools\CrySCompileServer\osx\profile`

To set up the remote shader compiler, edit the parameters below.

****

| Parameter Name | Description |
| --- | --- |
| MailError | Point this at an internal company email address where notifications about compilation errors should go. |
| TempDir | The cache directory where binary shaders are kept once compiled. This parameter has to point at a valid absolute path.  `C:\SHADER_CACHE` is the default path. |
| port | TCP port, which has to match the setting in the game `system_platform_shader_version.cfg` file. For examples, look at the `system_windows_pc.cfg`, `system_osx_metal.cfg`, or `system_android_es3.cfg` file. |
| MailServer | Your email server. |
| SCMailAddress | The address placed in the `From` field of email the remote shader compiler sends. |
| PrintCommands | When set to `1` (enabled), the remote shader compiler prints the commands it runs to build shaders. |
| PrintWarnings | When set to `1` (enabled), the remote shader compiler prints every compilation warning produced while generating shaders. |
| white_list | When set to `0.0.0.0/0`, the remote shader compiler accepts any IP, so any device can connect. Because that's a security risk, handle this parameter carefully. |
| DumpShaders | Set it to `1` (enabled) and the HLSL, GLSL, and metal shader output gets dumped. Those shaders land in the `Shaders/platform-compiler-shader_language` directory, where: [[See the AWS documentation website for more details]] |

**Example**
Here's what a finished `config.ini` file might look like.

```
MailError = shadererror@your_company.tld
MailInterval = 1
port = 61453
TempDir = C:\SHADER_CACHE
MailServer = your_email_server
SCMailAddress = RemoteShaderCompiler@your_company.tld
PrintWarnings = 1
```

### Creating an allow list for the Remote Shader Compiler

An allow list lets you name which IP addresses may connect to your remote shader compiler. When a computer's IP address isn't on the allow list, the remote shader compiler reports that an invalid computer attempted to connect and then drops the connection. That keeps data from being read by or sent to an invalid connection.

**To create an allow list for the remote shader compiler**

1. In the same folder that holds the remote shader compiler executable, create or open `config.ini`.

1. Into that file, add the parameter below.

`white_list` – Hand it the allowed IP addresses as a CIDR-format, comma-separated list. Every incoming connection request then gets validated against that list. Two addresses are appended for you automatically: the loopback address (127.0.0.1) plus the compiler's own.
**Note**
List multiple IP addresses as a comma-delineated list. Leave out any white space or empty lines.

**Example**
The example below lets computers or devices whose IP addresses match the allow list connect to the remote shader compiler.

```
white_list=10.53.180.37,10.53.104.220
```
The next entry lets computers or devices with an IP address of `192.168.0.`* connect to the remote shader compiler. The `/24` sets a 24-bit net mask. Specifying `/8` instead allows any address beginning with `192`, since that's only an 8-bit net mask.

```
white_list=192.168.0.1/24
```

### Location of Specific Shader Compilers

Within the remote shader compiler's root directory, each shader language or render API gets its own directory, with further subdirectories for the various version numbers. They sit in this directory:

`lumberyard_version\Tools\CrySCompileServer\Compiler`

Details about the path the remote shader compiler uses are in the `ShaderCache.cpp` file, under the function `mfGetShaderCompileFlags`.

Lumberyard supplies every appropriate shader compiler that lines up with the code of that version.

### Shader Cache Lists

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

![[Specify the server directory instead of the PC directory.]]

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
#### [ After ]

```
    # <DefaultProperties

p="pc"
       game="samplesproject"
       src="cache\${game}\server"
       trg="${game}_server_paks"
       />
   ```

------

1. Save the file.

1. Now, when you run `RC.exe`, you can hand the job to the new `xml` file.
**Example**

```
   rc.exe /job=path\to\RCJob_Generic_MakePaks_Server.xml /p=pc /game=my_game /trg=BinTemp\server_paks
   ```

## Environment Probes and Cubemaps

### Environment Probes and Cubemaps

Cube mapping turns the six sides of a cube into a material's texture. To build the cube map, the scene gets projected and rendered six times from a single vantage point — one render per face. The surrounding scene is thereby captured either as six separate square textures or folded into six zones of one texture. Whatever sits around the object is what this texture records. Because reflections can stay blurry unless you're imitating a mirror, cube maps remain fairly small while still doing a good job of depicting reflections.

Beyond reflections, cube maps drive shadow color, ambient diffuse, and particle diffuse. They behave like bounce lighting, pulling colors from the surroundings and feeding them straight into the diffuse texture of materials within their specified radius.

For details on using environment probes and cubemaps, see [Environment Lighting](enviro-lighting-intro.md)

Cube maps rely on image-based lighting. For more, see [Image-Based Lighting](mat-shaders-image-lighting.md).

## Height Map Ambient Occlusion

### Height Map Ambient Occlusion

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Ambient occlusion (AO) is a way of estimating, at every point in a scene, how much ambient light that point actually receives. How lit a given point is comes down to the surrounding geometry. A building's interior, say, sits more occluded — and so reads darker — than its more exposed outer walls.

Lumberyard uses height map-based ambient occlusion (AO), a fast and efficient way to deliver ambient occlusion across outdoor environments without prebaking. That makes it a fit for PC, consoles, and virtual reality headsets.

Working alongside screen space directional occlusion (SSDO), height map AO adds further shading cues that sharpen a scene's depth perception.

**To enable height map ambient occlusion**

1. Open the **Rollup Bar**, switch to the **Terrain** tab, and pick **Environment**.

1. Beneath **Terrain**, tick the **Height map AO** check box.

You can rein in how much influence height map AO exerts with clip volumes and vis areas. Each of those object types carries an **IgnoreHeightMap AO** check box that locally switches off height map AO inside the volume or area.

Evaluation runs at quarter-display resolution by default. You can change that with the **r_HeightMapAO** console variable, as the list below shows.

Heightmap AO draws on these console variables:
+ **r_HeightMapAO** – Sets the resolution at which evaluation runs. Values are: 0=off, 1=quarter resolution, 2=half resolution, 3=full resolution.
+ **r_HeightMapAOAmount** – Sets how strong the occlusion effect is once blended with the scene.
+ **r_HeightMapAORange**: – The area around the viewer that height map AO affects.
+ **r_HeightMapAOResolution** – The texture resolution of the height map used to approximate the scene.

## Image\-Based Lighting

### Image-Based Lighting

Image-based lighting is a rendering approach in which complex lighting is held in an environment map that gets projected onto a scene. Put plainly, a light probe or environment map is simply an image wrapped on a sphere.

An image whose colors fall within a small fixed band (0-255 on monitor displays) counts as LDR (low dynamic range). Move to HDR (high dynamic range) and a number of rendering effects turn sharper and more accurate (DOF, motion blur, bloom, dark materials, global illumination). The texture formats worth using vary with the image itself and with how much compression you need.

A close approximation of diffuse lighting comes from diffuse-convolving an environment map, which once more can be kept as a cube map. Bilinear filtering lets that texture run at a rather low resolution. You don't need mip maps here; in fact, including them can degrade the result, because the GPU computes ordinary mip mapping over each 2x2 pixel block, and artifacts from those 2x2 blocks may start to show.

## Shader Rendering System

### Shader Rendering System

The shaders in Lumberyard follow physically-based rendering (PBR), modeling the way light strikes objects through genuine physical laws and material properties. As a result, materials stay believable as the lighting around them changes. Even a rough sense of how light behaves against real objects pays off when you sit down to build materials.

Every shader carries its own set of shader parameters (**Shader Params**) and generation parameters (**Shader Generation Params**). Certain shader parameters only become visible once a related shader generation parameter has been enabled, and the same applies to some texture map slots (file paths) under **Texture Maps**. For a full list of shaders, see [Shader Reference](shader-ref-intro.md).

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
+ [Image-Based Lighting](mat-shaders-image-lighting.md)
+ [Environment Probes and Cubemaps](mat-shaders-environment-probes-intro.md)
+ [Height Map Ambient Occlusion](mat-shaders-heightmap_ambient_occlusion.md)
+ [Developing a Custom Shader](mat-shaders-custom-dev-intro.md)
