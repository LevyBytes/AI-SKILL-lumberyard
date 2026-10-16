# macOS Debugging and Troubleshooting

<a id="source-macos-debugging-and-troubleshooting-building-macos-games-creating-a-project-for-your-macos-games-running-macos-games-"></a> <a id="source-overview"></a> <a id="source-macos-debugging-and-troubleshooting"></a> <a id="source-macos-debugging-and-troubleshooting-1"></a>

This feature is in preview release and is subject to change.

Because Lumberyard ships with full source-code access, you can debug a macOS application in Xcode without any extra Lumberyard-specific procedure. For information about debugging and profiling your macOS application, see [Debugging] in the official Apple developer documentation.

**Unable to see activity in the shader compiler window**
Compiling, on demand, just the subset of shaders your game needs means connecting to the shader compiler running on your PC. You can check that your app connected properly and pulled every shader by watching the output in the shader compiler window. If that window still shows nothing, recheck your setup against the steps on the [Building Shaders for macOS Games](building-shaders-for-mac-os-games.md) page.

Cleaning the project does not create a full rebuild of the macOS application

A custom build step in Lumberyard produces the final executable plus temporary C++ object files, writing them to the `\BinTemp\darwin_x64_debug` or `\BinTemp\darwin_x64_profile` directory under your install location. Unlike an ordinary Xcode project, forcing a full rebuild of the macOS application means either manually clearing the output folder yourself or running one of these Waf commands from a Terminal window:
+ To build debug, run the following command: `lmbr_waf.sh clean_darwin_x64_debug`
+ To build profile, run the following command: `lmbr_waf.sh clean_darwin_x64_profile`
+ To build release, run the following command: `lmbr_waf.sh clean_darwin_x64_release`

**Observed frame rate varies greatly**
The frame rate you observe while running can shift with the build you launch (debug versus profile) and with whether the Xcode debugger is attached. To put the frame rate in the screen's upper-right corner, set the `r_DisplayInfo` configuration variable to **1** or above. Generated Xcode projects default their build scheme to debugging. To test or profile how fast your application runs, we suggest you [edit your active scheme] so it runs a profile build, and clear **Debug executable**.
