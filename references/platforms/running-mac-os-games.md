# Running macOS Games: Running macOS Games

<a id="source-running-macos-games"></a> <a id="source-running-macos-games-1"></a>

This feature is in preview release and is subject to change.

Before a game will run on a macOS machine, make sure the shader compiler (located in the `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile` directory) is up and running on your PC. For more information, see [Building Shaders for macOS Games](building-shaders-for-mac-os-games.md).

**To run your game on a macOS computer**

1. Open the Xcode solution you generated (found in the `Solutions` folder under the directory where you installed Lumberyard).

1. Build, run, and debug the application just as you would with any other Xcode project. For information, see [Launching Your Mac App].

1. (Optional) Load a different level by doing one of these:
   + Bring up the console window with the tilde (**~**) key, then type `map <name of map or level to load>`. The console offers tab completion, so pressing **Tab** after the map command lists the maps and levels you can load.
   + Edit your game's `autoexec.cfg` file so the `map` command points at a different map or level, then run the game from Xcode again.

For instance, with the Samples Project you would edit the `autoexec.cfg` file in the `/dev/SamplesProject` directory. On macOS the Advanced_RinLocomotion level is supported.

1. Move through your game with these controls:
   + Switch cameras with the buttons in the screen's lower right corner.
   + Move Rin in the Character Controller view using the mouse or keyboard (**WASD**).
   + Jump in the Character Controller view with the **Space** key.
[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/osx-game-deploying.md)
