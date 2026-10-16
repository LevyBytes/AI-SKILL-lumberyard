# iOS Debugging and Troubleshooting: iOS Debugging and Troubleshooting

<a id="source-ios-debugging-and-troubleshooting"></a> <a id="source-ios-debugging-and-troubleshooting-1"></a>

Because Lumberyard gives you the full source code, you can debug your iOS application in Xcode without any extra Lumberyard-specific steps. For details on debugging and profiling an iOS application, see [Debugging] in the official Apple developer documentation.

**Unable to see activity in the shader compiler window**
Compiling the subset of shaders your game needs, on demand, requires connecting to the shader compiler on your PC. Check the shader compiler window's output to confirm your app connected properly and pulled down all its shaders. If the window still shows nothing, verify your setup by following the instructions on the [Run the Remote Shader Compiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-run-the-remote-shader-compiler) page.

**Assets appear out of date on iOS devices**
Any changes you make and save to your project in Lumberyard Editor show up on your iOS device automatically the next time you deploy. Confirm your `cache` folder is shared between your PC and Mac. Should Xcode throw errors during deployment to your iOS devices, or your assets look stale on them, try cleaning the product from Xcode (click **Product**, **Clean**), which wipes the `.app` package built into `BinIos` or `BinIos.Debug` (debug builds) in the directory where Lumberyard was installed.

Cleaning the project does not create a full rebuild of the iOS application

Lumberyard runs a custom build step to produce the final executable and the temporary C++ object files, which land in the `\BinTemp\ios_debug` or `\BinTemp\ios_profile` directory under your Lumberyard install. Unlike an ordinary Xcode project, forcing a full rebuild of the iOS application means manually emptying the output folder or running one of these Waf commands from a Terminal window:
+ To build debug, run the following command: `lmbr_waf.sh clean_ios_debug`
+ To build profile, run the following command: `lmbr_waf.sh clean_ios_profile`
+ To build release, run the following command: `lmbr_waf.sh clean_ios_release`

**Observed frame rate varies greatly**
As your iOS application runs, the frame rate you see can shift depending on which build (debug or profile) you're running, whether the Xcode debugger is attached, and whether Metal API validation is on. To show the frame rate in the screen's upper right corner, set the `r_DisplayInfo` configuration variable to **1** or higher. A freshly generated Xcode project has its default build scheme set up for debugging. To test or profile how fast your application runs, we suggest you [edit your active scheme] to use a profile build. Clear **Debug executable** and switch off **Metal API Validation**. On top of that, set the target resolution with the `r_WidthAndHeightAsFractionOfScreenSize` console variable or with the `r_width` and `r_height` console variables in the `system_ios_ios.cfg` file. It defaults to 1, but dropping the target render resolution can help performance. When the target render resolution falls below the default (the device's native resolution), Lumberyard applies an anti-aliasing algorithm to keep visual quality close to native.
