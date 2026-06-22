# What Is The Amazon Lumberyard Asset Bundler

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

### What is the Amazon Lumberyard Asset Bundler?

At its heart the Asset Bundler is a command-line tool, `AssetBundlerBatch.exe`, together with a set of specific file formats the tool generates and reads.

### Prerequisites to use the Asset Bundler

Before the Asset Bundler will work for you, your game project has to meet the following criteria:
+ Lumberyard version 1.22 or later is installed.
+ You have a game project in Lumberyard version 1.22 or later. This is the project you want to generate asset bundles for.
+ The assets you're bundling have already been processed by the [Asset Processor](asset-pipeline-processor.md).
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

![[The steps used in the general process for bundling assets with Lumberyard.]]

In this example, the seeds are the assets Level1.pak and Level2.pak. Each of those `.pak` files points to Lumberyard slice files; the slices in turn point to the entity meshes inside them, and those meshes point on to the material and texture files that belong to the entities.

Once those product dependency relationships exist, the Asset Bundler walks the hierarchy beneath each seed and produces an asset list. Together with the bundle settings file you author, the asset lists drive assembly of the final bundle — a `.pak` file holding every dependent asset. Assets with no tie to a seed get left out of the final release bundle.

Every time the Asset Processor starts up — and that's on each Lumberyard launch — the Asset Bundler runs too. You can also invoke it directly from the command line through the `AssetBundlerBatch` command. For more on that, read the [Asset Bundler Command Line Reference](asset-bundler-command-line-reference.md).

To get going with the Asset Bundler, read these tutorials:
+ [Work with Asset Bundling and the Lumberyard Starter Game](asset-bundler-tutorial-release.md). Built around the Starter Game packaged with Lumberyard, this tutorial steps you through the general asset bundling process.
+ [Creating Basic Asset Bundles](asset-bundler-tutorial-release.md). This tutorial covers the simplest asset bundling and release case, working from a single seed. Once you've worked through it, read the extended tutorials for [multiple packages](asset-bundler-tutorial-multiple-bundles.md) and [delta patches](asset-bundler-tutorial-content-patches.md).

### Why define product dependencies?

Plenty of game projects cap the content going into their bundled builds. Commonly the aim is staying within a build-size target — the over-the-air download ceiling on iOS, for one. It can equally serve to fence off material you'd rather not release, content that might, say, land your game a negative ESRB rating. The product dependency system hands you tools for understanding why each asset wound up in your bundles. That lets you debug the references behind it and strip them out when you don't want a given asset.

Asset dependencies come in two types:
+ *Product dependencies*. A dependency of this kind ties two product assets together. It asserts a specific link between the pair, and usually you'll want each one present in the finished packaged build of your game.
+ *Source dependencies*. A dependency of this kind requires that a source asset be processed ahead of time, since output from processing it has to be on hand before the final product asset can be built. As an example, an asset-pipeline process operating on `Tree.fbx` has declared a source dependency on `Tree.mtl`. The `Tree.fbx` job stays parked until `Tree.mtl`'s job wraps up, which ensures `Tree.mtl`'s product details are ready when `Tree.fbx`'s job runs, feeding into generation of `Tree.fbx`'s product (here, a lone CGF file, `Tree.cgf`).

Across these topics, we mean *product dependencies* unless stated otherwise.

The Asset Bundler also lets you keep content you don't want to release out of the build through the [asset list comparison feature](asset-bundler-list-operations.md).

### How product asset dependencies are used by Lumberyard

Product dependencies are what generate asset lists out of seed lists. That goes a long way toward keeping the packaged content of your game releases manageable. Each dependency is written as a path — relative or absolute, optionally carrying the `*` wildcard — and an Asset Builder maintains it during processing. Within the Asset Builder, the `m_pathDependencies` variable holds the list of dependency paths.

Take, for instance, a game whose release build has one level. Your game holds a single tree. There's also a standalone test level — never meant to ship — whose sole content is a single rock.

![[Screenshot of a set of dependent assets represented as a folder and file structure on a disk.]]

In the asset bundling workflow used by Lumberyard releases before version 1.22, each individual file needed tracking and hand-adding into the game package. That generally meant spelling out wildcards. For simple builds it held up. The approach turned awkward, though, once a game fanned out across multiple bundles — bundles meant to serve content on demand, or to respect the firm package-size ceiling that platform restrictions impose. Keeping excluded content safely out of the way got tricky too, as when your game project carried assets barred from appearing in your release build.

Building on the file layout in the previous example, here's a simple diagram of the workflow in Lumberyard versions before 1.22:

![[A diagram of the legacy asset bundling workflow in Lumberyard.]]

Where a game project is more involved, that same workflow can take on a shape closer to this:

![[A diagram showing a more complex workflow for legacy asset bundling.]]

The bundling workflow in Lumberyard version 1.22 has fewer steps, fewer loopbacks, and less complex steps than prior versions did.

The next example shows a basic workflow for a simple game whose assets emit dependencies correctly.

![[New Asset Bundler dependency workflow.]]

For heftier game projects — those with file loads coded in C++ plus custom asset builders — the workflow tends instead toward something like this:

![[New Asset Bundler workflow for complex projects.]]

Under the previous bundling method, finding asset references in Lumberyard's tools meant learning how each asset worked. With the new asset bundling workflow, you only need to dig into the individual asset systems when a problem crops up, using [the missing asset scanning tools](asset-bundler-assets-verifying.md). It also gives you chances earlier in development to verify you're bundling the correct assets — unlike the previous method, whose verification tools applied only to a bundled release build.

### Asset Builders and the Asset Bundler

An Asset Builder is a standalone application that mainly translates intermediate assets into a platform-native asset format. Beyond that, an Asset Builder handles dependency tracking and the chores tied to managing asset metadata.

Lumberyard ships with Asset Builders covering many common asset types. To manage dependencies, the Asset Bundler relies on the information your project's Asset Builders produce. Working with custom asset types? You can [create your own Asset Builders](asset-builder-custom.md) so that proper asset management and bundling carry over to them in Lumberyard.

Take image Asset Builders, for instance: from any portable image asset they can produce a whole family of performance-tuned image formats. Running, the image Asset Builder assembles a dependency tree linking those performance formats back to the broader portable formats they came out of, marking each as dependent on its respective portable image format. Should you instead build the performance-oriented images by hand or via some separate process, those dependencies stay undefined and the Asset Bundler never learns of them.

Beyond processing your asset, Asset Builders work out whatever product or source asset dependencies exist and stash that record in an [Asset Catalog](asset-pipeline-asset-type-adding.md) the Asset Bundler can consult later. Concretely, "defining asset dependencies" amounts to revising your custom Asset Builder so it names every other asset the one under processing leans on. Getting this right matters, because accurate Asset Bundling is what lets you ship your game. Leave dependencies undefined and, come bundle-prep time, the Asset Bundler simply can't tell what your game requires — you might wind up missing assets, carrying a surplus, or shipping ones you didn't want. Define the dependencies across your Asset Builder(s), though, and you can trust you're packaging precisely the assets your game needs and nothing extra.

Building your own Asset Builders against the Asset Builder APIs is an option; such a builder can process the source files of your custom asset type and turn out files Lumberyard can use. A sample Asset Builder's source code ships in the `Games/CustomAssetExample/Code/Source/Builder` directory under your Lumberyard installation root.

For more information, see [the Asset Builder documentation](asset-builder-custom.md).

### Define dependencies in your Asset Builder

Alongside processing your asset, Asset Builders work out the product and source asset dependencies too, then keep that record in a database the Asset Bundler draws on down the line. Put plainly, to define an asset dependency you update your custom Asset Builder so that it spells out each additional asset the processed one relies on. This step is what makes accurate Asset Bundling — and therefore shipping your game — achievable. Skip it, and at bundle-prep time the Asset Bundler has no idea which assets your game depends on, so you risk a shortfall of assets, an overload of them, or some you never meant to release. Spell the dependencies out across your Asset Builders and the bundle ends up carrying exactly what your game calls for.

### Asset bundling and source control

The asset bundling process can spin out several different kinds of artifacts. We recommend tracking some of these in source control, following the suggested best practices in the table below.

**Asset bundling artifact storage best practices**

| File Extension | Source Control Details | File Storage Best Practices |
| --- | --- | --- |
| .seed | Keep your seed lists in source control. | If you're juggling several builds and squashing bugs in your game's older revisions, think about keeping versioned seed lists matched to each release. You could, for example, hold seed lists for multiple Steam releases, such as an unstable feature release alongside your stable one. If your game has a single release for one platform and your release pipeline is relatively simple, one version of a seed list will serve. Another option is to spread your game's seeds across multiple seed lists. Because the Asset Bundler can combine files at different steps of the process, the files used in earlier steps don't have to mirror your final output. |
| .assetlist | Keep your asset lists in source control. Doing so makes generating delta patches for your game more efficient. Those are the patches carrying only the files changed since your last release. | Store a separate asset list file in source control for each release you generate from them. Asset lists hold fingerprint information for each file. If you want a delta patch but lack the asset list from your game's previous version, you'd have to sync source control back to the exact moment you generated that first asset list. Keeping each version's asset list on its own can save you time later. For more information, see [Asset Bundling & Release Build Tutorial - Delta Bundles, Patching Content]. |
| .comparisonrules | If you use comparison rules, keep them in source control. | Storing your comparison rules in a file is an optional step in the asset bundling workflow. Comparison rule files help make sure you're generating your packaged game content the same way across multiple releases. |
| .bundlesettings | If you use bundle settings, keep them in source control. | Storing your bundle settings in a file is an optional step in the asset bundling workflow. Bundle settings files help make sure you're generating your packaged game content the same way across multiple releases. |
| .pak (asset bundles) | Don't store .pak files for your asset bundles in standard source control. Keep them in a separate secured file store. | Holding onto your previously released content can help when you're debugging problems. Asset bundles can be large, and diffing them isn't especially useful, so we recommend finding an alternate place to store them. If Git is your source control solution, Git LFS can be a useful home for these files. Amazon S3 is another option for storing your historical asset bundles. |

Consider the following example: a game with two sets of bundled content — assets the engine itself loads, and assets the game loads. In this scenario, the game has just released a version 2 update. Bundles have been created that move existing version 1 players up to version 2, while version 2 bundles only content for new players who don't have version 1 content.

The table that follows offers a few examples of the artifacts generated and used in bundling for this example scenario, along with how each is used.

**Example file artifacts in an Asset Bundler workflow**

| Files (Example) | Usage | Notes |
| --- | --- | --- |
| [[See the AWS documentation website for more details]] | The asset lists used to generate the bundles for version 1 of the game. | Keep these files in source control with the version baked into the file name. That lets you reuse them to generate delta patches for future game releases. |
| [[See the AWS documentation website for more details]] | Asset lists to generate bundles for version 2 of the game. | Keep these files in source control with the version baked into the file name. That makes them easy to reuse for generating delta patches in future game releases. |
| [[See the AWS documentation website for more details]] | These asset lists are generated as an interim step toward the game bundle. An asset list comparison that subtracts the engine asset list's content trims them down into the "engineRemoved" asset lists in the previous row. | You may produce interim asset lists that never feed a bundle directly. Committing them as a historical record is fine, though they won't get reused down the line for generating delta patches. |
| [[See the AWS documentation website for more details]] | The asset list comparison rules. One rule set generates the upgrade bundles between versions; the other strips assets in the engine asset list out of the game asset list. | Store comparison rules files in source control, so the same bundle creation process carries across every release. Versioning information stays out of the file name, since you're unlikely to need two versions at once. If you ever do, lean on your source control's history to retrieve the older version. |
| [[See the AWS documentation website for more details]] | The settings used to generate the bundles. | Store bundle settings files in source control, so the same bundle creation process carries across every release. |
| [[See the AWS documentation website for more details]] | The game's seed list. | Store your game's seed list in source control. As your game's content shifts, you'll add and remove seeds from it. Versioning information stays out of the file name, since needing two versions at once is unlikely. If you do, lean on your source control's history to retrieve older versions. |
| [[See the AWS documentation website for more details]] | The asset bundles generated for each release. | Hold onto your game content's packaged asset bundles, to use in your game's releases. You can store your game's packaged content in source control, but that's not optimal given these are large, binary files. We recommend a separate storage solution, such as Amazon S3, instead. |

### Additional Resources
+ [Asset Bundler Concepts and Terms](asset-bundler-concepts.md)
+ [Work with Asset Bundling and the Lumberyard Starter Game](asset-bundler-tutorial-release.md)
+ [Creating Basic Asset Bundles](asset-bundler-tutorial-release.md)
+ [Creating Multiple Asset Bundles](asset-bundler-tutorial-multiple-bundles.md)
+ [Creating Content Patch Bundles](asset-bundler-tutorial-content-patches.md)
+ [Migrating to the New Asset Bundler](asset-bundler-migrating.md)
