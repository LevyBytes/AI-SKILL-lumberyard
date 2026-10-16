# AssetBundler bundleSeed: Bundle from seed - `bundleSeed`, Options, Examples

<a id="source-bundle-from-seed---bundleseed"></a> <a id="source-options-1"></a> <a id="source-examples-2"></a>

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
