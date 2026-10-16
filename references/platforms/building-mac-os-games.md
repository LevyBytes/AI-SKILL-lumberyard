# Building macOS Games: Building macOS Games

<a id="source-building-macos-games"></a> <a id="source-building-macos-games-1"></a>

This feature is in preview release and is subject to change.

Before a game will run on a macOS machine, make sure the shader compiler (located in the `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile` directory) is up and running on your PC. For more information, see [Building Shaders for macOS Games](building-shaders-for-mac-os-games.md).

**To build your game for macOS**

1. On the Mac, open a Terminal window and go to the root of your Lumberyard installation (`lumberyard_version/dev`).

1. To create an Xcode project and ready the Lumberyard build system for your app, run the following command: `sh lmbr_waf.sh configure xcode_mac`
**Note**
Metal is the default renderer.

1. Build your game with one of these approaches:
   + Use a command line to build various targets of your game:
     + To build debug, run the following command: `sh lmbr_waf.sh build_darwin_x64_debug -p all`
     + To build profile, run the following command: `sh lmbr_waf.sh build_darwin_x64_profile -p all`
     + To build release, run the following command: `sh lmbr_waf.sh build_darwin_x64_release -p all`
   + Use Xcode and the generated solution located in the `Solutions` folder in the directory where you installed Lumberyard to build your game.
