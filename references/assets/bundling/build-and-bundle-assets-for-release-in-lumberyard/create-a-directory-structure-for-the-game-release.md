# Build and bundle assets for release in Lumberyard: Create a directory structure for the game release, Export level data

<a id="source-create-a-directory-structure-for-the-game-release"></a> <a id="source-export-level-data"></a>

1. Open a command prompt and move to the Lumberyard install root directory.

1. Make a directory to hold your game release. The command below creates the release directory `C:\Users\username\StarterGameRelease`:

```
   mkdir %USERPROFILE%\StarterGameRelease
```
**Note**
You're free to put this directory wherever you like, but the remaining steps assume it's at the path shown. Stashing it anywhere inside your Lumberyard install isn't advised — that makes spotting missing assets and diagnosing bundle problems harder.

1. Make a subdirectory to hold the game binaries and libraries:

```
   mkdir %USERPROFILE%\StarterGameRelease\release
```

1. Copy what's in the release build into the `StarterGameRelease\release` directory:

```
   xcopy /s Bin64vc142.Release %USERPROFILE%\StarterGameRelease\release
```

Should the prompt **Does *path* specify a file name or directory name on the target?** appear, pick **Directory**.
**Note**
A release build packs in some metadata, like debug symbols held in a `.pdb` file. As you ready your game to ship, strip out any compiler metadata that comes across but isn't needed to launch or run the title.

1. Make a subdirectory to hold the game data:

```
   mkdir %USERPROFILE%\StarterGameRelease\startergame
```

The rest of the steps here walk through building your game data and copying it into this directory.

### Export level data

1. Open the Lumberyard Editor and bring up the Starter Game level by choosing **File** > **Open Level** (Ctrl+O) and picking the **SinglePlayer** level.

1. From the Editor's main menu, choose **Game** > **Play Game** (Ctrl+G) to drop into Game mode. Roam the level so its shader assets load. Take in as much of it as you can so none get left behind.

You can also coax shaders to load by flying the camera around the editor's viewport, but be sure you cover the area near the player's starting point. Miss it and the standalone game executable comes up black.

1. From the Editor's main menu, choose **Game** > **Export to Engine** (Ctrl+E) to export the level data into a `.pak`.


Prerequisites: [owning Build and bundle assets for release in Lumberyard context](prerequisites.md).
