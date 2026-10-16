# AssetBundler bundles: Asset bundles - `bundles`, Options, Examples

<a id="source-asset-bundles---bundles"></a> <a id="source-options"></a> <a id="source-examples-1"></a>

Generating the final bundle (`.pak`) files that hold every asset from an asset list is the `bundles` command's job. Once created, a bundle can't be edited — only built again.

### Options

**--bundleSettingsFile**
 The bundle settings file to load. Where arguments are supplied that would override the settings file, the arguments win.
*Type:* Single-value argument
*Required:* No

**--assetListFile**
 The asset list file to draw on for bundle generation.
*Type:* Single-value argument
*Required:* No

**--outputBundlePath**
 Where the generated asset bundle gets written. An asset bundle uses the `.pak` file extension.
*Type:* Single-value argument
*Required:* No

**--bundleVersion**
The bundle format version to use for generation. `1` is the sole permitted value.
*Type:* Single-value argument
*Required:* No

**--maxSize**
 The ceiling, in MB, on an individual bundle's size. Any generated bundle that runs past that ceiling is broken into smaller bundles and named to match.
*Type:* Single-value argument
*Required:* No

**--platform**
 The platforms bundles get generated for. Defaults to the project's enabled platforms, set in `AssetProcessorPlatformConfig.ini`. Valid platform names sit in the platform configuration file or appear as folder names under `dev\Cache\ProjectName`.
*Type:* Multi-value argument
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing bundle files. Out of the box, a bundle won't be overwritten.
*Type:* Flag
*Required:* No

### Examples

Throughout the following examples, take it that the current project has the `pc`, `ios`, and `es3` platforms enabled.

**Example Create a bundle for PC using a settings file**
 Make an `assets_pc.pak` bundle for PC out of the `defaults_pc.bundlesettings` file:

```
Bin64vc141\AssetBundlerBatch.exe bundles --outputBundlePath assets.pak --bundleSettingsFile defaults.bundlesettings --platform pc
```

**Example Create bundles for all platforms**
Make bundles for all of a project's enabled platforms out of the `allAssets_pc.assetlist`, `allAssets_ios.assetlist`, and `allAssets_es3.assetlist` files:

```
Bin64vc141\AssetBundlerBatch.exe bundles --outputBundlePath assets.pak --maxSize 512 --assetListFile allAssets.assetlist
```
