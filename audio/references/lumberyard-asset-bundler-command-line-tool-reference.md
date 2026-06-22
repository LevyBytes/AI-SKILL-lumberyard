# Lumberyard Asset Bundler Command Line Tool Reference (part 1)

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

### Lumberyard Asset Bundler Command-Line Tool Reference

**Contents**
+ [General Use](#asset-bundler-command-line-reference-general)
  + [Options](#asset-bundler-command-line-reference-general-options)
+ [Seed lists - `seeds`](#asset-bundler-command-line-reference-seeds)
  + [Options](#asset-bundler-command-line-reference-seeds-options)
  + [Examples](#asset-bundler-command-line-reference-seeds-examples)
+ [Asset Lists - `assetLists`](#asset-bundler-command-line-reference-assetlists)
  + [Options](#asset-bundler-command-line-reference-assetlists-options)
  + [Examples](#asset-bundler-command-line-reference-assetlists-examples)
+ [Comparison rules - `comparisonRules`](#asset-bundler-command-line-reference-comparisonrules)
  + [Options](#asset-bundler-command-line-reference-comparisonrules-options)
  + [Examples](#asset-bundler-command-line-reference-comparisonrules-examples)
+ [Comparisons - `compare`](#asset-bundler-command-line-reference-compare)
  + [Options](#asset-bundler-command-line-reference-compare-options)
  + [Examples](#asset-bundler-command-line-reference-compare-examples)
+ [Bundle settings - `bundleSettings`](#asset-bundler-command-line-reference-bundlesettings)
  + [Options](#asset-bundler-command-line-reference-bundlesettings-options)
  + [Examples](#asset-bundler-command-line-reference-bundlesettings-examples)
+ [Asset bundles - `bundles`](#asset-bundler-command-line-reference-bundles)
  + [Options](#asset-bundler-command-line-reference-bundles-options)
  + [Examples](#asset-bundler-command-line-reference-bundles-examples)
+ [Bundle from seed - `bundleSeed`](#asset-bundler-command-line-reference-bundleseed)
  + [Options](#asset-bundler-command-line-reference-bundleseed-options)
  + [Examples](#asset-bundler-command-line-reference-bundleseed-examples)

A command-line tool named `AssetBundlerBatch` drives the Amazon Lumberyard Asset Bundler. Seed lists, asset lists, comparisons, and asset bundles all fall under this tool's management. Compiling assets into the format the bundler distributes is **not** the asset bundler's job — that belongs to the Asset Processor. Before you run the Asset Bundler, be sure to:
+ Turn on every platform you want assets bundled for. Which platforms are enabled is set by editing the `dev\AssetProcessorPlatformConfig.ini` file in your project.
+ Run the Asset Processor so that assets and their metadata are current.

**Note**
Every example command here is run from a project's `dev\` folder and assumes a build made with Visual Studio 2017 on Windows. On other platforms, the executable path and the path separators differ.

For definitions of the terms used throughout this reference, see [Asset Bundler Concepts and Terms](asset-bundler-concepts.md) or the [Glossary](ly-glos-chap.md).

### General Use

Here's the shape an `AssetBundlerBatch` command takes:

```
AssetBundlerBatch command --parameterWithArgs arg1,arg2 --flagParameter ...
```

Your project keeps the `AssetBundlerBatch` executable in its `dev\Bin64HostPlatform` folder. When you build on PC with Visual Studio 2017, for instance, the asset processor lands at `dev\Bin64vc141`.

Breaking the example invocation above into pieces:
+ `command` - The command you want the asset bundler to run. `seeds` and `assetLists` are examples.
+ `--parameterWithArgs` - A parameter that takes arguments. Where a parameter accepts more than one argument, you may either string the arguments together with a `,` and no whitespace, or repeat the parameter for each one:
  + `--parameterWithArgs arg1,arg2`
  + `--parameterWithArgs="arg1,arg2"`
  + `--parameterWithArgs arg1 --parameterWithArgs arg2`
  + `--parameterWithArgs="arg1" --parameterWithArgs="arg2"`

These parameter-writing styles mix and match however you please. Note, too, that not every argument accepts more than one input parameter.
+ `--flagParameter` - A flag that carries no arguments. Flags stand for boolean values and switch Asset Bundler features on or off.

Here's an example command:

```
Bin64vc141\AssetBundlerBatch seeds --seedFileList MyProject\AssetBundling\SeedLists\AllDependencies.seed ^
    --addPlatformToSeeds ^
    --platform ios,pc
```

### Options

Whatever Asset Bundler subcommand you run, the options in this section apply.

*--help-h*
With no command attached, prints the help text for `AssetBundlerBatch`. Attached to a command, prints that command's help information.
 *Type:* Flag
 *Required:* No

*--verbose*
Turns on fuller output messages. `Error` and `Warning` messages then carry the file name and line number that produced them. Use this flag when poring over source files or producing output for debugging.
 *Type:* Flag
 *Required:* No

### Seed lists - `seeds`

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

### Asset Lists - `assetLists`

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
 The [assetList examples](#asset-bundler-command-line-reference-assetlists-examples) demonstrate each of these behaviors.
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

### Examples

Throughout the following examples, take it that the `testFile.seed` seed list exists and that the `pc`, `ios`, and `es3` platforms are enabled.

**Example Display default assets**
 Show which asset lists the seed lists for the Lumberyard Engine and enabled Gems would build for a project's default platforms:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --addDefaultSeedListFiles --print
```

**Example Display asset lists for default platforms**
 Feed in an asset list and the project's default platforms to show that asset list's contents:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile assetListFile.assetlist --print
```

**Example Create an asset list and debug file from a seed list**
 Build an asset list `testList_pc.assetlist` and debug data `testList_pc.assetlistdebug` out of the `testFile.seed` seed list:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist ^
    --seedListFile testFile.seed ^
    --platform pc ^
    --generateDebugFile
```

**Example Display asset list contents for a platform**
 Show the contents of the `testList_pc.assetlist` file:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist --platform pc --print
```

**Example Regenerate asset lists from a seed list**
Rebuild every asset list from the `testFile.seed` seed list, overwriting the `testList_pc.assetlist` file should it exist:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist --seedListFile testFile.seed --allowOverwrites
```

### Comparison rules - `comparisonRules`

Generating comparison rules files is the `comparisonRules` command's job. Those files feed the [compare](#asset-bundler-command-line-reference-compare) subcommand as input. A comparison rules file is a pre-built description of which operations to run and in what sequence. For more on comparison rules, see [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).

### Options

**--comparisonRulesFile**
 The comparison rules file you're generating.
*Type:* Single-value argument
*Required:* Yes

**--comparisonType**
 The comparison types to run, in the sequence given. The valid values are:
+ *0* or *delta*: Delta comparison
+ *1* or *union*: Union
+ *2* or *intersection*: Intersection
+ *3* or *complement*: Complement
+ *4* or *filePattern*: FilePattern
+ *5* or *intersectionCount*: IntersectionCount
 For more on how each of these rules acts on input files, see [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).
 The `intersectionCount` comparison type can't share a rule list with any other comparison type.
*Type:* Multi-value argument
*Required:* Yes

**--filePatternType**
 Which style of file pattern matching to run against the supplied file patterns. The valid values are:
+ *0*: Run wildcard matching - the `*` character stands in for any number of characters
+ *1*: Run regular expression matching
*Type:* Multi-value argument. You have to supply as many `--filePatternType` parameters as there are FilePattern arguments to the `--comparisonType` argument.
*Required:* No

**--filePattern**
 The file patterns from which the roster of files compared by the matching `--comparisonType` gets built. Each pattern is read per its corresponding `--filePatternType` parameter.
*Type:* Multi-value argument. You have to supply as many `--filePattern` parameters as there are FilePattern arguments to the `--comparisonType` argument.
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing comparison rules files. Out of the box, existing files stay put.
*Type:* Flag
*Required:* No

### Examples

**Example Generate a delta and filter for XML files**
 Build a comparison rules file that runs a delta comparison and then trims the results down to XML files alone:

```
Bin64vc141\AssetBundlerBatch.exe comparisonRules --comparisonRulesFile deltaFilterXML.rules ^
     --comparisonType delta,filePattern ^
     --filePatternType 0 ^
     --filePattern "*xml"
```

### Comparisons - `compare`

The `compare` command takes asset lists in pairs as input, runs a comparison operation, and writes the result out as a new asset list. For the details of comparison operations, see [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).

### Options

**--comparisonRulesFile**
 The comparison rules file the rules load from. Comparisons drawn from the rules file run ahead of any comparisons passed as arguments, in the order the rules file was built with.
*Type:* Single-value argument
*Required:* No

**--comparisonType**
The comparison types applied to the input files. The first `--comparisonType` parameter goes against the first arguments of `--firstAssetListFile` and `--secondAssetListFile`, the second comparison against the second parameters of those arguments, and onward.
 The valid values are:
+ *0* or *delta*: Delta comparison
+ *1* or *union*: Union
+ *2* or *intersection*: Intersection
+ *3* or *complement*: Complement
+ *4* or *filePattern*: FilePattern
+ *5* or *intersectionCount*: IntersectionCount
 For more on how each of these rules acts on input files, see [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).
 The `intersectionCount` comparison type can't pair with any other comparison type.
*Type:* Multi-value argument
*Required:* Yes

**--filePatternType**
 Which style of file pattern matching to run against the supplied file patterns. This argument's valid values are:
+ *0*: Run wildcard matching - the `*` character stands in for any number of characters
+ *1*: Run regular expression matching
*Type:* Multi-value argument. You have to supply as many `--filePatternType` parameters as there are `FilePattern` comparison arguments to the `--comparisonType` argument.
*Required:* No

**--filePattern**
 The file patterns used to match asset file paths drawn from the inputs. Each pattern is read per its corresponding `--filePatternType` parameter. The first pattern goes with the first `FilePattern` comparison type that turns up, the second with the second, and onward.
*Type:* Multi-value argument. You have to supply as many `--filePattern` parameters as there are `FilePattern` comparison arguments to the `--comparisonType` argument.
*Required:* No

**--firstAssetListFile**
 The files serving as the first input set for comparison.
*Type:* Multi-value argument. You have to supply as many `--firstAssetListFile` parameters as there are arguments to the `--comparisonType` argument.
*Required:* No

**--secondAssetListFile**
 The files serving as the second input set for comparisons that call for a second input file. The `FilePattern` and `IntersectionCount` comparison types don't draw on this argument.
*Type:* Multi-value argument. You have to supply as many `--secondAssetListFile` parameters as there are non-`FilePattern` arguments to the `--comparisonType` argument.
*Required:* No

**--output**
 The output files holding the result of each comparison that runs. An output file may be a file or a variable handed over from another comparison. A variable opens with the `$` character. For more on variables, see [Amazon Lumberyard Asset List Comparison Operations](asset-bundler-list-operations.md).
*Type:* Multi-value argument. You have to supply as many `--output` parameters as there are parameters to the `--comparisonType` argument.
*Required:* No

**--print**
 What this argument does shifts depending on whether it arrives as a flag or with a parameter list.
+ **Flag (no arguments)**: Writes out, to the console, whatever the comparison finally produced.
+  **With arguments**: Once every comparison wraps up, sends the contents of each argument to the console. Those arguments may be files or variables.
*Type:* Multi-value argument or flag
*Required:* No

**--allowOverwrites**
 Permits overwriting of existing output files. Out of the box, existing files stay put.
*Type:* Flag
*Required:* No

### Examples

**Example Compare to generate a delta**
 Build a new asset list `deltaAssetList.assetlist` from the files that show up in either `firstAssetList_pc.assetlist` or `secondAssetList_pc.assetlist` but not in both:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType delta ^
     --firstAssetFile firstAssetList_pc.assetlist ^
     --secondAssetFile secondAssetList_pc.assetlist ^
     --output deltaAssetList.assetlist
```

**Example Compare based on file path matching**
 Build a new asset list `filePatternAssetList.assetlist` holding only the XML files out of the `assetList_pc.assetlist` file:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType filePattern ^
    --filePatternType 0 ^
    --filePattern "*.xml" ^
    --firstAssetFile assetList_pc.assetlist ^
    --output filePatternAssetList.assetlist
```

**Example Count intersection across multiple asset lists**
Run `intersectionCount` over `engine_pc.assetlist`, `game_pc.assetlist`, and `patch_pc.assetlist` to print the assets turning up 2 or more times across any of those asset lists:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType intersectionCount ^
    --firstAssetFile engine_pc.assetlist,game_pc.assetlist,patch_pc.assetlist ^
    --print
```

### Bundle settings - `bundleSettings`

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
