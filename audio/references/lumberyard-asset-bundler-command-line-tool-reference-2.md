# Lumberyard Asset Bundler Command Line Tool Reference (part 2)

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

**--maxSize**
 Names the ceiling, in MB, on an individual bundle's size. Any generated bundle that runs past that ceiling is broken into smaller bundles and named to match.
*Type:* Single-value argument
*Required:* No

**--platform**
 The platforms whose bundle settings get updated. Defaults to the project's enabled platforms, set in `AssetProcessorPlatformConfig.ini`. Valid platform names sit in the platform configuration file or appear as folder names under `dev\Cache\ProjectName`.
*Type:* Multi-value argument
*Required:* No

**--print**
 Prints out the bundle settings file's contents once every value has been modified.
*Type:* Flag
*Required:* No

### Examples

The examples below take it that this project has these platforms enabled: `pc`

**Example Set default max bundle size and asset list for PC**
 Make a bundler settings file `defaults_pc.bundlesettings` for PC with the maximum bundle size at 1024MB and the `allAssets_pc.assetlist` asset list as its input:

```
Bin64vc141\AssetBundlerBatch.exe bundleSettings --bundleSettingsFile defaults.bundlesettings ^
    --maxSize 1024 ^
    --assetListFile allAssets.assetlist ^
    --platforms pc
```

### Asset bundles - `bundles`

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

### Bundle from seed - `bundleSeed`

Generating bundles straight from seeds and their dependencies — with no intermediate asset list in between — is the `bundleSeed` command's job. The only input it draws on is the required seeds, and the only output it turns out is bundle files.

### Options

**--addSeed**
The seeds to draw on for bundle file generation. Every asset dependency of those seeds rides along in the bundle too. Pass the argument parameters as cache-relative paths to pre-processed assets.
*Type:* Multi-value argument
*Required:* Yes

**--bundleSettingsFile**
 The bundle settings file to load. Where arguments are supplied that would override the settings file, the arguments win.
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
 The platforms whose bundle settings get updated. Defaults to the project's enabled platforms, set in `AssetProcessorPlatformConfig.ini`. Valid platform names sit in the platform configuration file or appear as folder names under `dev\Cache\ProjectName`.
*Type:* Multi-value argument
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing bundle files. Out of the box, a bundle won't be overwritten.
*Type:* Flag
*Required:* No

### Examples

**Example Regenerate bundle for a seed**
 Rebuild the bundle `processed.pak` for the `example.cgf` asset and all its dependencies, capping the size at 512MB.

```
Bin64vc141\AssetBundlerBatch.exe bundleSeed --addSeed example.cgf --outputBundlePath processed.pak --maxSize 512 --allowOverwrites
```
