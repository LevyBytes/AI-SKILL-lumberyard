# Building Lumberyard projects: Building Lumberyard projects, Your First Lumberyard Build, Topics

<a id="source-building-lumberyard-projects"></a> <a id="source-building-lumberyard-projects-1"></a> <a id="source-your-first-lumberyard-build"></a> <a id="source-topics"></a>

Compiling your Amazon Lumberyard game sits at the heart of development — it's how debugging, testing, and distribution all happen. This part of the guide covers setting up your Lumberyard builds, kicking off a first build, understanding the build types on offer and their purposes, and working with the Waf build system.

For steps on bundling assets and shipping them in a release build, see [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md).

### Your First Lumberyard Build

Among the earliest things to tackle in Lumberyard is setting up the build system and watching your [configured game project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md) run as either a stand-alone executable or a Visual Studio Solution.

**Note**
Building your Lumberyard game requires a copy of [Microsoft Visual Studio 2017] if, in Lumberyard Setup Assistant, you chose any of these options:
Compile the game code
Compile the engine and asset pipeline
Compile the Lumberyard Editor and tools

**Configure and build a Lumberyard game**

1. Launch a command line window and move into the `Lumberyard_version\dev` directory.

1. Set up the build system:

```
   lmbr_waf configure
```

1. Compile your game project in profiling mode:

```
   lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
```

How long the build runs depends on your hardware.

For the broad steps behind a release build in Lumberyard, see [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md). Details on building releases for Android and iOS live in [Developing for Android and iOS with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-support-intro.md).

### Topics

| Topic | Description |
| --- | --- |
| [Game Build Types in Amazon Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-types.md) | Learn about the available types of Amazon Lumberyard builds and when to use them during development. |
| [Using the Waf Build System](../build-tools/waf/using-the-waf-build-system.md) | Learn about the Waf build system, which is used by Lumberyard to configure and build game code. |
| [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) | Run through a tutorial and learn how to use the Asset Bundler, along with Waf, to create release builds. |
| [Adding Custom Game Icons](adding-custom-game-icons.md) | Add a custom icon to display in your game's window as part of a release. |
