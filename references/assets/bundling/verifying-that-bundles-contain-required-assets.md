# Verifying that Bundles Contain Required Assets

<a id="source-verifying-that-bundles-contain-required-assets-using-bundle-mode-to-test-bundles-bundle-game-assets-in-amazon-lumberyard-creating-image-processing-presets-"></a> <a id="source-overview"></a> <a id="source-verifying-that-bundles-contain-required-assets"></a> <a id="source-verifying-that-bundles-contain-required-assets-1"></a> <a id="source-when-you-start"></a> <a id="source-while-you-develop-your-game"></a> <a id="source-before-you-build-a-seed-list"></a> <a id="source-after-you-have-a-seed-list"></a> <a id="source-in-development-builds"></a> <a id="source-in-release-builds"></a>

After your team turns out a release build with bundled game assets, you'll want confirmation that the bundles carry everything needed to ship the game. Throughout the development process, reach for the tools of the Lumberyard asset bundling system to confirm that your asset bundles hold the assets they require.

A good habit is to confirm your bundles hold their required assets across every phase of development:

1. When you start

1. While you develop

1. In development builds

1. In release builds

### When You Start

As your game starts taking shape, make sure you set up the references to whatever assets your product needs at runtime. To learn how to emit product dependencies for your custom asset types, see the [Declare Product Dependencies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) section on the [Creating a Custom Asset Builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md) page.

### While You Develop Your Game

Bundling assets later in development can throw errors. Bundling sooner is one way to sidestep them. Even so, before you've nailed down a seed list or built any bundles, there are moves you can make to head off nasty surprises down the line.

### Before You Build a Seed List

Ahead of building a seed list, the missing dependency scanner can hunt for asset references that might be short a dependency. See [Using the Missing Dependency Scanner](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md) for more.

### After You Have a Seed List

Once a seed list is built but before you bundle the assets, the Asset Validation Gem lets you confirm that asset loads trace back to seeds. See [Using the Asset Validation Gem to Verify Seeds](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-asset-validation-gem.md) for more.

### In Development Builds

With bundles generated for your game, run it in bundle mode against a development build of the editor or launcher. While bundle mode is on, the `sys_report_files_not_found_in_paks` console variable surfaces any asset files absent from your game `.pak` files. See [Using Bundle Mode to Test Bundles](using-bundle-mode-to-test-bundles/enabling-bundle-mode.md) for more.

### In Release Builds

Just as with development builds, bundle mode together with the `sys_report_files_not_found_in_paks` console variable will turn up missing asset files in release builds. See [Using Bundle Mode to Test Bundles](using-bundle-mode-to-test-bundles/enabling-bundle-mode.md) for more.

**Topics**
+ [When You Start](verifying-that-bundles-contain-required-assets.md)
+ [While You Develop Your Game](verifying-that-bundles-contain-required-assets.md)
+ [In Development Builds](verifying-that-bundles-contain-required-assets.md)
+ [In Release Builds](verifying-that-bundles-contain-required-assets.md)
+ [Using the Missing Dependency Scanner](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md)
+ [Using the Asset Validation Gem to Verify Seeds](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-asset-validation-gem.md)
+ [Using Bundle Mode to Test Bundles](using-bundle-mode-to-test-bundles/enabling-bundle-mode.md)
