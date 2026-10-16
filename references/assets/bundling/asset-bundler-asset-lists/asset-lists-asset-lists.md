# AssetBundler assetLists: Asset Lists - `assetLists`, Options

<a id="source-asset-lists---assetlists"></a> <a id="source-options-2"></a>

Managing and creating asset lists is the `assetLists` command's job. Check the `--assetListFile` argument for how platform data gets baked into asset list file names. An asset list file carries the `.assetlist` extension.

This command needs an existing asset cache for each platform you supply. To keep that cache current, update the supported platforms and run the Asset Processor.

### Options

**--assetListFile**
The base name for the platform-specific asset list files that get generated. Its path has to be writable, and the file name has to carry the `.assetlist` extension. You may give this argument either an absolute path or one relative to the engine root.
The generated asset list files are named from this argument's value plus the supplied platforms. Pass `path\assetFile.assetlist` and each platform produces an asset file as `path\assetFile_Platform.assetlist` — so `assetFile.assetlist` on the `pc` platform becomes `assetFile_pc.assetlist`.
Every `assetLists` invocation has to carry either the `--assetListFile` argument or the `--print` flag.
*Type:* Single-value argument
*Required:* No

**--seedListFile**
 The seed list used to build the asset list. Pairs with other arguments that supply seeds.
*Type:* Single-value argument
*Required:* No

**--addSeed**
 Individual seeds used to build the asset list. Pairs with other arguments that supply seeds.
 Note that `.slice` files, though they're built and sit in the asset cache, aren't product assets and yield no dependencies when used as seeds. Steer clear of using them as seeds.
*Type:* Multi-value argument
*Required:* No

**--addDefaultSeedListFiles**
 Pulls in, on its own, the default seed lists for the Lumberyard Engine, the default project, and every enabled Gem. Stated as paths relative to `lumberyard_dev`, the files defining the default assets are:
+  **Engine** – `Engine\Engine_Dependencies.xml`
+  **Gems** – `Gems\gem_name\Assets\gem_name_Dependencies.xml`
+  **Project** – `project_name\project_name_Dependencies.xml`
Out of the box, the project dependencies cover pre-loaded particle libraries and game-wide audio while leaving level-specific audio out.
Pairs with other arguments that supply seeds.
*Type:* Flag
*Required:* No

**--skip**
A roster of assets to leave out. It can take in both seed assets and any dependencies the asset processor turned up. The value is a comma-separated roster of cache-relative paths to assets already pre-processed.
*Type:* Multi-value argument
*Required:* No

**--platform**
The platforms this command runs against. Defaults to every platform the current project supports. To change which platforms are supported, edit `AssetProcessorPlatformConfig.ini`.
You'll find enabled platform names inside the `AssetProcessorPlatformConfig.ini` file or as directories under `dev\Cache\ProjectName`.
*Type:* Multi-value argument
*Required:* No

**--print**
 Prints out a roster of every product dependency. What this argument does hinges on which other arguments reach the `AssetBundlerBatch argumentList` command:
+ `--assetListFile` without operations: Reads an existing asset list off disk and shows its contents.
+ `--assetListFile` with operations: Builds a fresh asset list and shows its contents.
+ Without `--assetListFile`: Shows the contents of whatever asset list would be built.
 The [assetList examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-assetlists-examples) demonstrate each of these behaviors.
Every `AssetBundlerBatch assetLists` command has to carry either the `--assetListFile` argument to build new asset lists or the `--print` flag to write information to the console.
*Type:* Flag
*Required:* No

**--dryRun**
 Runs without building any new asset lists.
*Type:* Flag
*Required:* No

**--generateDebugFile**
Builds a file holding extra detail about asset inclusion, meant for debugging. Inside it sits a hierarchical roster of every asset within the asset list file, along with which seeds flagged each asset as a product dependency. This debug file is kept in the same path as the `--assetListFile`, under the `.assetlistdebug` extension.
 This argument needs `--assetListFile`. Use the `--print` argument and the generated files' output shows in the console — not the debug file's output.
*Type:* Flag
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing asset files. Out of the box, an existing asset list won't be regenerated.
*Type:* Flag
*Required:* No
