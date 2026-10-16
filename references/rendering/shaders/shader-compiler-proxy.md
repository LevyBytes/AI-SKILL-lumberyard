# Shader Compiler Proxy: Shader Compiler Proxy

<a id="source-shader-compiler-proxy"></a> <a id="source-shader-compiler-proxy-1"></a>

Certain mobile devices reach the network only over a USB TCP/IP tunnel and may have no direct route to a shader compiler server. Lumberyard's shader compiler proxy component lets such devices relay their shader compiler requests across the Asset Processor connection.

This proxy link is good only for reaching the shader compiler server on that protocol; it isn't a general-purpose network bridge or tunnel. To put the shader compiler proxy to work, open the `system_assetsplatform.cfg` file and adjust these values:
+ `r_ShaderCompilerServer = IP address of shader compiler server` – Points to the shader compiler server as seen from the machine running `AssetProcessor.exe`. For instance, **localhost** works when the Asset Processor and the shader compiler server share one computer.
+ `r_ShadersRemoteCompiler = 1` – Compiles shaders remotely.
+ `r_AssetProcessorShaderCompiler = 1` – Sends the shader compiler through the Asset Processor. Leave it off (not 1) and the device tries to connect straight to the shader compiler server at the IP you set.
