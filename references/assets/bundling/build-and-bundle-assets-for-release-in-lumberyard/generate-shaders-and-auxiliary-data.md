# Build and bundle assets for release in Lumberyard: Generate shaders and auxiliary data, Generate game asset bundles

<a id="source-generate-shaders-and-auxiliary-data"></a> <a id="source-generate-game-asset-bundles"></a>

1. Open a command prompt and move to `lumberyard_dir\dev\Tools\CrySCompileServer\x64\profile`.

1. Kick off the shader compiler. **Don't close the command prompt.**

```
   CrySCompileServer.exe
```

1. Open a second command prompt and move to the Lumberyard install root directory.

1. Compile and package the shaders:

```
   lmbr_pak_shaders.bat StarterGame D3D11 pc
```

Once the shaders are built, close the command prompt window running `CrySCompileServer.exe`.

1. Copy the compiler-generated shader `.pak` files into the game data folder:

```
   copy build\pc\StarterGame\* %USERPROFILE%\StarterGameRelease\startergame
```

1. Produce the game's auxiliary data:

```
   Tools\Python\python3 BuildReleaseAuxiliaryContent.py --platforms pc --buildFolder Bin64vc142
```

That auxiliary data takes in the configuration the engine and game lean on for loading, plus the level data.

1. Copy the auxiliary data over to the release directory:

```
   xcopy /s startergame_pc_paks %USERPROFILE%\StarterGameRelease
```

### Generate game asset bundles

1. Open a command prompt and move to the Lumberyard install root directory.

1. Bundle the assets the game engine needs:

```
   Bin64vc142\AssetBundlerBatch.exe assetLists --addDefaultSeedListFiles --assetListFile engine.assetlist
   Bin64vc142\AssetBundlerBatch.exe bundles --assetListFile engine_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\engine.pak
```

That turns out the `engine_pc.pak` file in your release folder. Whatever the engine and gems depend on lives in the engine pak.

1. Bundle game content and level assets:

```
   Bin64vc142\AssetBundlerBatch.exe assetLists ^
        --addSeed Levels\Game\SinglePlayer\level.pak ^
        --addSeed project.json ^
        --addSeed gems.json ^
        --addSeed scripts/ai/navigation.xml ^
        --assetListFile startergame.assetlist
   Bin64vc142\AssetBundlerBatch.exe bundles --assetListFile startergame_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\startergame.pak
```

That turns out the `startergame_pc.pak` file in your release folder.
**Important**
`--addSeed` wants a path measured from your project folder (for source assets) or from the asset cache (for product assets). With Starter Game, the project's source assets sit in `lumberyard_dir\dev\StarterGame`. When adding a seed, steer clear of absolute paths and of paths measured from the current directory.


Prerequisites: [owning Build and bundle assets for release in Lumberyard context](prerequisites.md).
