# Building Your iOS App: Step 6: Build Code from a Command Line

<a id="source-step-6-build-code-from-a-command-line"></a>

Set up and build the various targets of your app according to how you're developing. A debug, profile, or release build is available.
+ Debug – Lets you watch your code execute under a debugger. This build is the slowest to run.
+ Profile – Lets you debug your code, though some of it may be optimized and harder to trace. This build runs faster on your iOS device.
+ Release – Bundles in every required asset and shader `.pak` file for a release version of your iOS game. This build runs the fastest, but generating it takes special steps. For more information, see [Creating a Release App](../creating-a-release-app/preparing-your-code.md).

Building code from a command line adds one more step before your app will run on an iOS device. In Xcode, open the `LumberyardiOSSDK.xcodeproj` project generated in the `lumberyard_version/dev/Solutions/` directory. From there, choose your device, then follow the usual flow to build and run on it, set breakpoints, and inspect variables.

**To build code from a command line**

1. On your macOS computer, in a Terminal window, navigate to the `lumberyard_version/dev/` directory.

1. Build various targets of your game:
   + To build debug, type: `sh lmbr_waf.sh build_ios_debug -p all`
   + To build profile, type: `sh lmbr_waf.sh build_ios_profile -p all`
   + To build release, type: `sh lmbr_waf.sh build_ios_release -p all`


Prerequisites: [owning Building Your iOS App context](configure-a-game-project.md).
