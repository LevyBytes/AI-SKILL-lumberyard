# Game Startup Sequence

<a id="source-game-startup-sequence-using-the-resource-compiler-image-tool-importing-assets-into-lumberyard-job-dependency-for-asset-pipeline-"></a> <a id="source-overview"></a> <a id="source-game-startup-sequence"></a> <a id="source-game-startup-sequence-1"></a>

A compiled Lumberyard game boots in this order:

1. The game reads the `bootstrap.cfg` file, which must contain the following information at a minimum:
   + Name of the game, and optionally, the name of the game DLL, if it differs from the game name.
   + Whether or not to connect to the Asset Processor on startup or listen for an incoming connection instead.
   + Whether or not to wait for an established connection before proceeding.
   + Whether or not to enable the virtual file system (VFS), which allows you to read assets remotely from a connected computer instead of having to deploy them to the game device. This also is required for live reloading to function on non-PC operating systems.
   + Which kind of assets to load. For example, you could configure the Android runtime to load `es3` assets, or `pc` assets, or `metal` assets. This determines which directory the game looks in for the assets so that the appropriate directory is also used for VFS.

1. The `lyconfig_default.xml` file is read.

1. VFS comes up and is switched on, after which every file access routes through the VFS system. Apart from the `bootstrap.cfg` file, executables, DLLs, and the related OS files, nothing else needs deploying to the device; everything else can be reached remotely.

1. The `system_game OS_assets.cfg` file is read, where `assets` are the assets named in the `bootstrap.cfg` file.
