# AssetBundler bundleSettings: Lumberyard Asset Bundler Command Line Tool Reference, Examples

<a id="source-lumberyard-asset-bundler-command-line-tool-reference-part-2"></a> <a id="source-examples"></a>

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


Prerequisites: [bundleSettings command and preceding options](asset-bundler-bundle-settings.md).
