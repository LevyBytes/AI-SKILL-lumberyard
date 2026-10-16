# Build and bundle assets for release in Lumberyard

<a id="source-build-and-bundle-assets-for-release-in-lumberyard-working-with-the-asset-pipeline-and-asset-files-using-asset-processor"></a> <a id="source-overview"></a> <a id="source-build-and-bundle-assets-for-release-in-lumberyard"></a> <a id="source-build-and-bundle-assets-for-release-in-lumberyard-1"></a> <a id="source-prerequisites"></a> <a id="source-configure-lumberyard-to-build-the-starter-game-project"></a> <a id="source-create-a-release-build"></a>

Drawing on the [Starter Game sample project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-starter-game.md), this walkthrough takes you through compiling the code and assets needed to ship a Lumberyard title. By the finish you'll know how to:
+ Produce a release build of your game's executable.
+ Lay out the directory structure a release build wants.
+ Compile shaders and generate shader paks.
+ Compile auxiliary data, such as configuration information and gem assets.
+ Assemble bundled content using the asset bundling system.
+ Run a stand-alone release build for your project.

### Prerequisites

You'll want each of the following in place before running the procedures here:
+ Amazon Lumberyard. [Download the latest version of Amazon Lumberyard].
+ Visual Studio 2017 or Visual Studio 2019 installed and set up for C++ development. The commands shown here build with Visual Studio 2019. On Visual Studio 2017, swap every `vc142` for `vc141` and every `vs2019` for `vs2017`. [Download Visual Studio from Microsoft].
+ (Recommended) A bit of background on [Asset Bundler concepts and terminology](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-concepts.md). Seed lists and asset lists drive the bundles built here.

### Configure Lumberyard to build the Starter Game project

1. Launch the Amazon Lumberyard Project Configurator.

1. Pick **Starter Game**, then over at the Project Configurator screen's top-right click **Set as default**.

1. Open a command prompt and move to the Lumberyard root directory at `lumberyard_dir\dev`.

1. Set up Starter Game's build system and generate the configuration files:

```
   lmbr_waf configure
```

### Create a release build

1. Open a command prompt and move to the Lumberyard install root directory.

1. Make a profile build with the **all** build spec. How long this takes hinges on your hardware.

```
   lmbr_waf build_win_x64_vs2019_profile -p all
```

Running this guarantees your editor, asset processor, asset builders, and the rest of your edit-time content are current. It's also a prerequisite for shader generation.

1. Produce a release build with the **game_and_engine** build spec. This too depends on your hardware, though it should finish quicker than a full profile build.

```
   lmbr_waf build_win_x64_vs2019_release -p game_and_engine
```
