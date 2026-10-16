# Remote Shader Compiler

<a id="source-remote-shader-compiler-environment-probes-and-cubemaps-height-map-ambient-occlusion-image-based-lighting-"></a> <a id="source-overview"></a> <a id="source-remote-shader-compiler"></a> <a id="source-remote-shader-compiler-1"></a> <a id="source-running-the-remote-shader-compiler"></a>

Lumberyard's remote shader compiler application is a convenient way to compile shaders during development. The shader compiler can live on a PC or Mac sitting on your local network server, reachable over TCP. A Lumberyard machine hands its shader source file to that server, which compiles the file and ships the result back. A remote shader compiler is required by almost every renderer; the lone exception is DX11 on a PC, where running one is optional for local development.

What the remote shader compiler does is record every shader combination the game has asked for up to now. During development, the recommended setup is a remote shader compiler server that every designer, developer, and tester points at while the game is being built. Doing so accumulates a comprehensive shader list (`ShaderList.txt`), from which you generate the shaders and pack them into `.pak` files for the game.

Should you prefer it, the shader compiler can instead run locally on a PC rather than as a central remote shader compile server.

Lumberyard also produces a `ShaderList.txt` of its own, capturing each shader combination requested on that particular Lumberyard instance. For a release, that local `ShaderList.txt` covers shader generation as long as the whole game was built on one Lumberyard instance. If instead a team spreads across many levels or a very large map, leaning solely on the file-system copy of `ShaderList.txt` risks leaving some shaders out.

From a PC, the remote shader compiler can produce shaders for Lumberyard on the systems listed here. The options shown next to each system are explained under [Game Development Configuration](shader-cache-lists.md).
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
+ [Running the Remote Shader Compiler](running-the-remote-shader-compiler.md)
+ [Location of Specific Shader Compilers](configuration.md)
+ [Shader Cache Lists](shader-cache-lists.md)
+ [Game Development Configuration](shader-cache-lists.md)
+ [Creating Paks for Server Assets](shader-cache-lists.md)

### Running the Remote Shader Compiler

The remote shader compiler, **CrySCompileServer**, can be found in these directories:
+ PC – `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile\`
+ Mac – `lumberyard_version\dev\Tools\CrySCompileServer\osx\profile\`

A [configuration file](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-config) is also on hand for setting the TCP port the server application listens on.

You can start the remote shader compiler by launching `CrySCompileServer.exe` by hand. More often, though, it makes sense to register it as a service so it always comes up with the operating system.

Since shader requests run in parallel, you might see noticeable lag picking up shaders at runtime.
