# Running the Shader Compiler on Amazon EC2: Installing VNC Software, Connecting to the Shader Compiler

<a id="source-installing-vnc-software"></a> <a id="source-connecting-to-the-shader-compiler"></a>

With the Amazon EC2 instance in place, install virtual network computing (VNC) software so you can run the shader compiler on the instance.

**To install VNC software**

1. Using a remote desktop connection, log in to the Amazon EC2 instance.
**Note**
On a Mac, grab Remote Desktop App from the App Store first.

1. Download and install your preferred [VNC software].

1. On your Amazon EC2 instance, run the VNC server.

1. Terminate the remote desktop session.

1. On your local PC, install a VNC client.

1. Using the VNC connection, run the shader compiler on the Amazon EC2 instance.

1. Leave the VNC window open and then follow the steps in [Connecting to the Shader Compiler](installing-vnc-software.md).

### Connecting to the Shader Compiler

Use the steps below to reach the shader compiler.

**To connect to the shader compiler**

1. On your computer, open the platform configuration file:
   + For Android, open the `system_android_es3.cfg` file (located in the `lumberyard_version\dev` directory).
   + For iOS, open the `system_ios_ios.cfg` file (located in the `lumberyard_version\dev` directory).

1. Edit the configuration file so `r_ShaderCompilerServer` holds the public IP address of your Amazon EC2 instance. The Amazon EC2 console will give you that IP address.

1. Run your game on your device to connect to the EC2 instance and compile the shaders.


Prerequisites: [owning Running the Shader Compiler on Amazon EC2 context](prerequisites.md).
