# Generating Shader Combinations: Generating Shader Combinations

<a id="source-generating-shader-combinations"></a> <a id="source-generating-shader-combinations-1"></a>

Confirm that the [Remote Shader Compiler](remote-shader-compiler/running-the-remote-shader-compiler.md) has already been set up correctly before you begin. Everyone playing the game, QA especially, should be able to reach the remote shader compiler. Aim to have everyone working on a given game project point at the same remote shader compiler.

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
