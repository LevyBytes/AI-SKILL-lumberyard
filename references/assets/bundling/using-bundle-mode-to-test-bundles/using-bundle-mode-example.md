# Using Bundle Mode to Test Bundles: Using Bundle Mode Example

<a id="source-using-bundle-mode-example"></a>

The walkthrough below shows bundle mode in action. Here, game mode is entered while a bundle is absent.

**To test bundle mode**

1. At the console window, type this command:

```
   sys_report_files_not_found_in_paks 1
```

That `1` argument tells it to report missing files as log entries instead of warnings or errors.

1. Switch into game mode. A run of Missing from bundle errors comes up.
Illustration: Missing from bundle errors in the console window. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)).

1. Type the `loadbundles` command so the level's bundles load.
Illustration: Using the loadbundles command. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)).

The error count drops, though a few assets are still absent. The seed-related commands of the [Asset Validation Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-asset-validation-gem.md) can help you find them.

1. Reach for the Asset Validation gem's `addseedpath` command to bring in a bundle that's likely missing.

```
   addseedpath levels\milestone2\level.pak
```

1. Type the `listknownassets` command.
Illustration: Listing known assets in the console. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)).

1. Look the output over. Below, it points to missing button assets.
Illustration: Identifying missing assets in the output. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)).

As for those button assets, the bundle was packaged some time back and needs repackaging. Other assets, though, are still absent too.

1. Add the absent assets into the level's seed list.

1. Run the level's [bundling commands](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md).

1. Drop the bundles into the `Bundles` directory.

1. Type an `assetbundlerbatch assetlists` command, like the one below. Tack on the `--print` argument to inspect the output. The command in the example is one line, broken up here for readability.

```
   assetbundlerbatch assetlists 
         --addseed levels\milestone2\level.pak 
         --addseed levels\milestone2\milestonecutscene.scriptevents 
         --addseed levels\milestone2\hardcodedassetreference.luac 
         --print
```

1. Confirm the output looks the way you expect.

1. Type the `assetbundlerbatch assetlists` command once more to bundle the assets, this time leaving off the `--print` argument. The example command is one line, broken up here for readability.

```
   assetbundlerbatch assetlists 
         --addseed levels\milestone2\level.pak 
         --addseed levels\milestone2\milestonecutscene.scriptevents 
         --addseed levels\milestone2\hardcodedassetreference.luac 
         --platform pc 
         --assetlistfile DemoLevelList.assetlist
```

Output:

```
   Saving Asset List file to ( G:\P4\dev\DemoLevelList_pc.assetlist )...
   Save successful! ( G:\P4\dev\DemoLevelList_pc.assetlist )
```

1. Type an `assetbundlerbatch bundles` command, like the one below.

```
   assetbundlerbatch bundles 
         --assetlistfile DemoLevelList_pc.assetlist 
         --platform pc 
         --outputbundlepath G:\P4\dev\DemoProject\Bundles\milestone2.pak
```

Output:

```
   Creating Bundle ( G:\P4\dev\DemoProject\Bundles\milestone2_pc.pak )...
   Bundle ( G:\P4\dev\DemoProject\Bundles\milestone2_pc.pak ) created successfully!
```

1. Type the `loadbundles` command to bring the bundles back in, then switch into game mode.
Illustration: All loaded assets are now in bundles. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)).

Every asset that loaded on entering game mode now sits in a bundle.


Prerequisites: [owning command, object or section context](enabling-bundle-mode.md).
