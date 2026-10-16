# AssetBundler bundleSettings: Bundle settings - `bundleSettings`, Options

<a id="source-bundle-settings---bundlesettings"></a> <a id="source-options-5"></a>

Managing the bundle settings file — a configuration file letting you keep frequently-used bundle configurations on hand for reuse and automation — is the `bundleSettings` command's job.

### Options

**--bundleSettingsFile**
 The bundle settings file this command edits when it runs. Where that file already exists, only the settings the invocation names get changed.
*Type:* Single-value argument
*Required:* Yes

**--assetListFile**
 Names the asset list file to draw on for bundle generation.
*Type:* Single-value argument
*Required:* No

**--outputBundlePath**
 Names where the generated asset bundle gets written. An asset bundle uses the `.pak` file extension.
*Type:* Single-value argument
*Required:* No

**--bundleVersion**
 Names the bundle format version to use for generation. `1` is the sole permitted value.
*Type:* Single-value argument
*Required:* No
