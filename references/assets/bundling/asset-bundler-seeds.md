# AssetBundler seeds: Seed lists - `seeds`, Options, Examples

<a id="source-seed-lists---seeds"></a> <a id="source-options-1"></a> <a id="source-examples"></a>

Seed lists, the opening phase of the Asset Bundler workflow, are managed with the `seeds` command. A seed list file carries the `.seed` extension.

This command needs an existing asset cache for each platform you supply. To keep that cache current, update the supported platforms and run the Asset Processor.

### Options

**--seedListFile**
The seed list you're modifying and saving. It has to be writable and carry the `.seed` extension. If it isn't there yet, it gets created. You may give this argument either an absolute path or one relative to the engine root.
*Type:* Single-value argument
*Required:* Yes

**--addSeed**
Adds seeds to the seed list for the `--platform` values. Where a seed is absent for one of the named platforms, those invalid platforms are skipped. The value here may be any number of cache-relative paths to pre-processed assets.
 Note that `.slice` files, though they're built and sit in the asset cache, aren't product assets and yield no dependencies once added to a seed list. Steer clear of using them as seeds.
*Type:* Multi-value argument
*Required:* No

**--removeSeed**
Strips the `--platform` values off the given seeds. When a seed isn't available for a platform, that one is skipped. A seed isn't fully gone from the seed list until it has no platforms left attached.
*Type:* Multi-value argument
*Required:* No

**--addPlatformToSeeds**
Tacks the `--platform` values onto every seed in the seed list. Should a seed be invalid for a given platform, a warning names the affected seed and the platform that triggered it, and the seed updates for the rest of its valid platforms.
*Type:* Flag
*Required: No*

**--removePlatformFromSeeds**
Strips the `--platform` values from every seed in the seed list. Where that would clear all platforms off an existing seed, the seed is left alone and a warning prints. Use `--removeSeed` to take a seed off a seed list.
*Type:* Flag
*Required:* No

**--print**
Prints out the seed list's contents once the operations have run.
*Type:* Flag
*Required:* No

**--platform**
The platforms this command runs against. Defaults to every platform the current project supports. To change which platforms are supported, edit `AssetProcessorPlatformConfig.ini`.
 You'll find platform names inside the `AssetProcessorPlatformConfig.ini` file or as folder names under `dev\Cache\ProjectName`.
*Type:* Multi-value argument
*Required:* No

**--updateSeedPath**
Refreshes the relative path of every seed in the seed list.
*Type:* Flag
*Required:* No

**--removeSeedPath**
Clears the relative path hints off every seed in the seed list. Handy for when you plan to share your seed list with a third party.
*Type:* Flag
*Required:* No

### Examples

Throughout the following examples, take it that the current project has the `pc`, `ios`, and `es3` platforms enabled.

**Example Add seed**
 Make the `testFile.seed` seed list if it's not there, and add `asset1.pak` and `asset2.pak` as seeds for the `PC` platform:

```
 Bin64vc141\AssetBundlerBatch.exe seeds --seedListFile testFile.seed ^
    --addSeed cache\asset_path\asset1.pak,cache\asset_path\asset2.pak ^
    --platform pc
```

**Example Add platforms**
 Tack the `ios` and `es3` platforms onto every seed in the `testFile.seed` seed list:

```
Bin64vc141\AssetBundlerBatch.exe seeds --seedListFile testFile.seed --addPlatformToSeeds --platform ios,es3
```

**Example Display seed list contents**
 Print out the `testFile.seed` file's contents, including the absolute and relative paths of every asset serving as a seed:

```
Bin64vc141\AssetBundlerBatch.exe seeds --seedListFile testFile.seed --print
```
