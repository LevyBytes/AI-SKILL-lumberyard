# Remote Shader Compiler

<a id="source-remote-shader-compiler-configuration"></a> <a id="source-creating-an-allow-list-for-the-remote-shader-compiler"></a> <a id="source-location-of-specific-shader-compilers"></a>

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
| DumpShaders | Set it to `1` (enabled) and the HLSL, GLSL, and metal shader output gets dumped. Those shaders land in the `Shaders/platform-compiler-shader_language` directory, where: `platform` is `PC`, `Mac`, `iOS` or `Android`; `compiler` is `D3D11_FXC`, `GLSL_HLSL`, `METAL_HLSLcc` or `METAL_LLVM_DXC`; `shader_language` is `D3D11`, `GL_4`, `GLES3_1`, `GLES3_0` or `METAL`. |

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


Prerequisites: [owning Remote Shader Compiler context](running-the-remote-shader-compiler.md).
