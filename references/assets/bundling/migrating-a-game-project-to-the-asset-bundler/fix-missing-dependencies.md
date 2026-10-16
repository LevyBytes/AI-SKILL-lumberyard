# Migrating a Game Project to the Asset Bundler

<a id="source-migrating-a-game-project-to-the-asset-bundler"></a> <a id="source-migrating-a-game-project-to-the-asset-bundler-1"></a> <a id="source-fix-missing-dependencies"></a> <a id="source-create-release-build-with-new-asset-bundling-system"></a> <a id="source-release-build-sample-scripts"></a>

Got an existing Lumberyard project and want the new Asset Bundler handling your game assets? Work through the steps below to bring your project up to date:
+ Repair missing product dependencies.
+ Produce a release build from files the Asset Bundler generates.

### Fix Missing Dependencies

The Asset Bundler counts on product dependency information being accurate and complete, so that every asset the runtime needs makes it into the asset bundle. This procedure shows you how to put new and existing Lumberyard tools to work finding and fixing missing product dependencies.

1. Pin down which product dependencies your project is missing. For projects not yet using asset bundling, the missing dependency scanner tool is well suited to flushing those gaps out.
   + [Using the Missing Dependency Scanner](../../pipeline/using-the-missing-dependency-scanner/taking-action.md)
   + [Resolving Missing Assets](../../pipeline/resolving-missing-assets/missing-product-dependencies.md)

1. Revise your custom asset builders so they emit product dependencies. Remember to push false positive results onto the exclusion list by way of the file tagging system.
   + [Implement the Callback for ProcessJobFunction](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md#asset-builder-custom-create-builder-class-processjob-callback)
   + [Using the File Tagging System to Include or Exclude Assets](../../pipeline/using-the-file-tagging-system-to-include-or-exclude-assets.md)

1. Build a seed list and add your required assets to it as seeds. You can author a dependencies XML file (such as `Check Engine/Engine_Dependencies.xml`) to include optional assets or to add multiple seeds via wildcards. Reference the dependencies XML file from the seed list.
   + [What is the Amazon Lumberyard Asset Bundler?](../what-is-the-amazon-lumberyard-asset-bundler/prerequisites-to-use-the-asset-bundler.md)

1. Once the missing product dependencies are added and the seed lists are built, confirm that product dependencies are emitting correctly using the Asset Validation Gem with seed mode turned on.
   + [Using the Asset Validation Gem to Verify Seeds](../using-the-asset-validation-gem-to-verify-seeds.md)

1. Produce asset bundles using the Asset Bundler command line tools.
   + [Build and bundle assets for release in Lumberyard](../build-and-bundle-assets-for-release-in-lumberyard/prerequisites.md)
   + [Lumberyard Asset Bundler Command-Line Tool Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md)

1. Have the system load the bundles you created in Step 5. Then switch on bundle mode to spot any missing assets in the bundle. Ideally you'd see none, though clearing every one isn't required.
   + [Using Bundle Mode to Test Bundles](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md)

### Create Release Build with New Asset Bundling System

Once you've generated asset bundles to ship with your game, point your release build process at the new asset bundling system. Use the instructions below to generate content — asset bundles included — for a release build.

1. Set up your game project and mark it as the active project. Head over to the starter game walkthrough ([Build and bundle assets for release in Lumberyard](../build-and-bundle-assets-for-release-in-lumberyard/prerequisites.md)) and work through Steps 1 through 4. Be sure to substitute your own game project name for "StartGame." The walkthrough's instructions are for PC builds; if your game targets another operating system such as macOS, iOS, or Android, name the correct profile in your `lmbr_waf` and `lmbr_pak_shaders` calls.

1. If your game runs on the PC operating system, you're set to create its release build. You can do that through command line calls, as laid out in Steps 5 through 6 of the starter game walkthrough. Or, write custom scripts to generate your asset bundles and make `.pak` files for your content. The samples covered in the next section are yours to customize.

1. If your game runs on any operating system other than PC, follow these steps:

1. Create a custom RC config file. You can use the file `RCJob_Generic_MakeAuxiliaryContentPC.xml` as a template and update the operating system and any OS-specific settings.

1. Create a customized batch file. You can use the file `Build_AssetBundler_AuxiliaryContent_PC.bat` as a template and update the operating system. You also must update the reference to the RC config file to point to the file that you created in the previous step.

1. Run the customized batch file to generate auxiliary data and the asset bundles.

1. Add the new bundle files to the directory `gamename_platform_paks/gamename`. You can do this manually or create custom scripts based on the samples described in the next section.

### Release Build Sample Scripts

The sample scripts below show how you can streamline and automate the basic release build chores for your game projects.
+ [`generate_bundle.py`](generate-bundle-py-complete-example.md) – This script drives the Lumberyard command line calls that produce asset bundle files.
+ [`ProjectName_MakePaks.py`](project-name-make-paks-py.md) – This script builds a folder named `gamename_pc_paks` and copies the base bundle files into the subfolder `gamename_platform_paks/gamename`.
