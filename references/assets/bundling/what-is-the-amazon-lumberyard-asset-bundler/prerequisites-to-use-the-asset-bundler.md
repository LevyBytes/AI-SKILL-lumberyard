# What Is The Amazon Lumberyard Asset Bundler

<a id="source-what-is-the-amazon-lumberyard-asset-bundler"></a> <a id="source-what-is-the-amazon-lumberyard-asset-bundler-1"></a> <a id="source-prerequisites-to-use-the-asset-bundler"></a> <a id="source-why-use-the-asset-bundler"></a> <a id="source-how-do-i-use-the-asset-bundler"></a> <a id="source-why-define-product-dependencies"></a>

At its heart the Asset Bundler is a command-line tool, `AssetBundlerBatch.exe`, together with a set of specific file formats the tool generates and reads.

### Prerequisites to use the Asset Bundler

Before the Asset Bundler will work for you, your game project has to meet the following criteria:
+ Lumberyard version 1.22 or later is installed.
+ You have a game project in Lumberyard version 1.22 or later. This is the project you want to generate asset bundles for.
+ The assets you're bundling have already been processed by the [Asset Processor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-processor.md).
+ Visual Studio 2017 or Visual Studio 2019 (any edition) is installed and set up for C++ development.

### Why use the Asset Bundler?

The Asset Bundler frees you from having to work out by hand which assets your game needs to include and which to leave out, which can save real time. Imagine a working folder holding 10,000 assets while the finished game uses only 5,000 of them. You want to ship just those 5,000. Tracking that manually turns complicated and expensive in a hurry.

The Lumberyard Asset Bundler makes shipping exactly the assets a release uses more reliable and more repeatable. The reliability rests on an underlying dependency system that tells the Asset Bundler which assets to include. Change your game by adding or removing assets, and the next Asset Bundler run folds those changes in or out automatically. The repeatability rests on underlying configuration files that keep results consistent across different Asset Bundler runs.

Adopting the Asset Bundler pays off three ways overall: your release packages come out smaller, the odds of shipping unused or unsuitable content drop, and managing assets gets more effective.

### How do I use the Asset Bundler?

Generating a platform-specific asset bundle (an iOS-specific release, say, or a console-specific one) with the Asset Bundler follows these broad steps:

1. **Define your seeds**. Typically a *seed* is a top-level asset — a `.pak` file holding a whole game or game level, for example. At least one seed has to be declared in a seed list, a file that carries the `.seed` suffix.

1. **Generate your asset lists**. Working through each seed declared in your seed list, the Asset Bundler then descends recursively through every dependent asset, folding them all into one complete asset list. The asset lists it produces carry the `.assetlist` suffix.

1. **Configure your bundle settings**. Provide a configuration file — the "bundle settings file," carrying the suffix `.bundlesettings` — that holds every specific setting, the maximum bundle size among them, used when creating a release bundle for your game.

1. **Bundle your assets**. Feeding on both the asset list and the bundle settings files, the Asset Bundler utility — `AssetBundlerBatch.exe` — assembles a release bundle in `.pak` form.

How the Asset Bundler relates these pieces and walks the bundling process is laid out in the diagram below.

Illustration: The steps used in the general process for bundling assets with Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

In this example, the seeds are the assets Level1.pak and Level2.pak. Each of those `.pak` files points to Lumberyard slice files; the slices in turn point to the entity meshes inside them, and those meshes point on to the material and texture files that belong to the entities.

Once those product dependency relationships exist, the Asset Bundler walks the hierarchy beneath each seed and produces an asset list. Together with the bundle settings file you author, the asset lists drive assembly of the final bundle — a `.pak` file holding every dependent asset. Assets with no tie to a seed get left out of the final release bundle.

Every time the Asset Processor starts up — and that's on each Lumberyard launch — the Asset Bundler runs too. You can also invoke it directly from the command line through the `AssetBundlerBatch` command. For more on that, read the [Asset Bundler Command Line Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md).

To get going with the Asset Bundler, read these tutorials:
+ [Work with Asset Bundling and the Lumberyard Starter Game](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md). Built around the Starter Game packaged with Lumberyard, this tutorial steps you through the general asset bundling process.
+ [Creating Basic Asset Bundles](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md). This tutorial covers the simplest asset bundling and release case, working from a single seed. Once you've worked through it, read the extended tutorials for [multiple packages](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-multiple-bundles.md) and [delta patches](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-content-patches.md).

### Why define product dependencies?

Plenty of game projects cap the content going into their bundled builds. Commonly the aim is staying within a build-size target — the over-the-air download ceiling on iOS, for one. It can equally serve to fence off material you'd rather not release, content that might, say, land your game a negative ESRB rating. The product dependency system hands you tools for understanding why each asset wound up in your bundles. That lets you debug the references behind it and strip them out when you don't want a given asset.

Asset dependencies come in two types:
+ *Product dependencies*. A dependency of this kind ties two product assets together. It asserts a specific link between the pair, and usually you'll want each one present in the finished packaged build of your game.
+ *Source dependencies*. A dependency of this kind requires that a source asset be processed ahead of time, since output from processing it has to be on hand before the final product asset can be built. As an example, an asset-pipeline process operating on `Tree.fbx` has declared a source dependency on `Tree.mtl`. The `Tree.fbx` job stays parked until `Tree.mtl`'s job wraps up, which ensures `Tree.mtl`'s product details are ready when `Tree.fbx`'s job runs, feeding into generation of `Tree.fbx`'s product (here, a lone CGF file, `Tree.cgf`).

Across these topics, we mean *product dependencies* unless stated otherwise.

The Asset Bundler also lets you keep content you don't want to release out of the build through the [asset list comparison feature](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).
