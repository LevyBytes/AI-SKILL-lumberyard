# Building Game Assets for macOS Games: Building Game Assets for macOS Games

<a id="source-building-game-assets-for-macos-games"></a> <a id="source-building-game-assets-for-macos-games-1"></a>

This feature is in preview release and is subject to change.

Building a macOS game with Lumberyard begins with building the assets bundled into the application. Every built asset lands in the `cache` folder of your Lumberyard installation. Build the Samples Project, for instance, and its assets are written to the `lumberyard_version\dev\cache\SamplesProject\osx_gl` directory. That first Samples Project asset build can run as long as an hour, though later incremental changes typically process nearly at once.

**Note**
After editing your game in Lumberyard Editor on your PC, you have to move the refreshed assets over to your Mac by whatever method you like — source control, for example. For information, see [Using the Perforce Plugin with Lumberyard](../setup/using-the-perforce-plugin-with-lumberyard.md).

**To build macOS game assets on your Mac**

1. On the Mac, shut down every running Asset Processor instance.

1. Open the `bootstrap.cfg` file (found in the `lumberyard_version/dev` directory) and set `sys_game_folder` to **SamplesProject** (or whichever project you intend to build), then save.

1. Open the `AssetProcessorPlatformConfig.ini` file (found in the `lumberyard_version/dev` directory), uncomment `osx_gl=enabled` by deleting the leading semicolon, and comment out `pc=enabled` by adding a leading semicolon. Save the file.

1. From a command line window, go to the `lumberyard_version/dev/BinMac64` directory and launch Asset Processor (either the GUI or batch build) to process and build your game assets.
