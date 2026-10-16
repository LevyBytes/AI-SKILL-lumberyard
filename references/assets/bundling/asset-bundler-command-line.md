# Lumberyard Asset Bundler Command Line Tool Reference

<a id="source-lumberyard-asset-bundler-command-line-tool-reference-part-1"></a> <a id="source-lumberyard-asset-bundler-command-line-tool-reference"></a> <a id="source-general-use"></a> <a id="source-options"></a>

**Contents**
+ [General Use](asset-bundler-command-line.md)
  + [Options](asset-bundler-command-line.md#source-options)
+ [Seed lists - `seeds`](asset-bundler-seeds.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-seeds-examples)
+ [Asset Lists - `assetLists`](asset-bundler-asset-lists/asset-lists-asset-lists.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-assetlists-examples)
+ [Comparison rules - `comparisonRules`](asset-bundler-comparison-rules.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-comparisonrules-examples)
+ [Comparisons - `compare`](asset-bundler-compare/comparisons-compare.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-compare-examples)
+ [Bundle settings - `bundleSettings`](asset-bundler-bundle-settings.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-bundlesettings-examples)
+ [Asset bundles - `bundles`](asset-bundler-bundles.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-bundles-examples)
+ [Bundle from seed - `bundleSeed`](asset-bundler-bundle-seed.md)
  + [Options](asset-bundler-command-line.md#source-options)
  + [Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md#asset-bundler-command-line-reference-bundleseed-examples)

A command-line tool named `AssetBundlerBatch` drives the Amazon Lumberyard Asset Bundler. Seed lists, asset lists, comparisons, and asset bundles all fall under this tool's management. Compiling assets into the format the bundler distributes is **not** the asset bundler's job — that belongs to the Asset Processor. Before you run the Asset Bundler, be sure to:
+ Turn on every platform you want assets bundled for. Which platforms are enabled is set by editing the `dev\AssetProcessorPlatformConfig.ini` file in your project.
+ Run the Asset Processor so that assets and their metadata are current.

**Note**
Every example command here is run from a project's `dev\` folder and assumes a build made with Visual Studio 2017 on Windows. On other platforms, the executable path and the path separators differ.

For definitions of the terms used throughout this reference, see [Asset Bundler Concepts and Terms](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-concepts.md) or the [Glossary](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md).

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
