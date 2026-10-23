# What Is The Amazon Lumberyard Asset Bundler

<a id="source-how-product-asset-dependencies-are-used-by-lumberyard"></a> <a id="source-asset-builders-and-the-asset-bundler"></a> <a id="source-define-dependencies-in-your-asset-builder"></a> <a id="source-asset-bundling-and-source-control"></a>

Product dependencies are what generate asset lists out of seed lists. That goes a long way toward keeping the packaged content of your game releases manageable. Each dependency is written as a path — relative or absolute, optionally carrying the `*` wildcard — and an Asset Builder maintains it during processing. Within the Asset Builder, the `m_pathDependencies` variable holds the list of dependency paths.

Take, for instance, a game whose release build has one level. Your game holds a single tree. There's also a standalone test level — never meant to ship — whose sole content is a single rock.

Illustration: Screenshot of a set of dependent assets represented as a folder and file structure on a disk. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

In the asset bundling workflow used by Lumberyard releases before version 1.22, each individual file needed tracking and hand-adding into the game package. That generally meant spelling out wildcards. For simple builds it held up. The approach turned awkward, though, once a game fanned out across multiple bundles — bundles meant to serve content on demand, or to respect the firm package-size ceiling that platform restrictions impose. Keeping excluded content safely out of the way got tricky too, as when your game project carried assets barred from appearing in your release build.

Building on the file layout in the previous example, here's a simple diagram of the workflow in Lumberyard versions before 1.22:

Illustration: A diagram of the legacy asset bundling workflow in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

Where a game project is more involved, that same workflow can take on a shape closer to this:

Illustration: A diagram showing a more complex workflow for legacy asset bundling. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

The bundling workflow in Lumberyard version 1.22 has fewer steps, fewer loopbacks, and less complex steps than prior versions did.

The next example shows a basic workflow for a simple game whose assets emit dependencies correctly.

Illustration: New Asset Bundler dependency workflow. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

For heftier game projects — those with file loads coded in C++ plus custom asset builders — the workflow tends instead toward something like this:

Illustration: New Asset Bundler workflow for complex projects. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-overview.md)).

Under the previous bundling method, finding asset references in Lumberyard's tools meant learning how each asset worked. With the new asset bundling workflow, you only need to dig into the individual asset systems when a problem crops up, using [the missing asset scanning tools](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-assets-verifying.md). It also gives you chances earlier in development to verify you're bundling the correct assets — unlike the previous method, whose verification tools applied only to a bundled release build.

### Asset Builders and the Asset Bundler

An Asset Builder is a standalone application that mainly translates intermediate assets into a platform-native asset format. Beyond that, an Asset Builder handles dependency tracking and the chores tied to managing asset metadata.

Lumberyard ships with Asset Builders covering many common asset types. To manage dependencies, the Asset Bundler relies on the information your project's Asset Builders produce. Working with custom asset types? You can [create your own Asset Builders](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md) so that proper asset management and bundling carry over to them in Lumberyard.

Take image Asset Builders, for instance: from any portable image asset they can produce a whole family of performance-tuned image formats. Running, the image Asset Builder assembles a dependency tree linking those performance formats back to the broader portable formats they came out of, marking each as dependent on its respective portable image format. Should you instead build the performance-oriented images by hand or via some separate process, those dependencies stay undefined and the Asset Bundler never learns of them.

Beyond processing your asset, Asset Builders work out whatever product or source asset dependencies exist and stash that record in an [Asset Catalog](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-type-adding.md) the Asset Bundler can consult later. Concretely, "defining asset dependencies" amounts to revising your custom Asset Builder so it names every other asset the one under processing leans on. Getting this right matters, because accurate Asset Bundling is what lets you ship your game. Leave dependencies undefined and, come bundle-prep time, the Asset Bundler simply can't tell what your game requires — you might wind up missing assets, carrying a surplus, or shipping ones you didn't want. Define the dependencies across your Asset Builder(s), though, and you can trust you're packaging precisely the assets your game needs and nothing extra.

Building your own Asset Builders against the Asset Builder APIs is an option; such a builder can process the source files of your custom asset type and turn out files Lumberyard can use. A sample Asset Builder's source code ships in the `Games/CustomAssetExample/Code/Source/Builder` directory under your Lumberyard installation root.

For more information, see [the Asset Builder documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md).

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
| `EngineContent_v1.assetlist`, `Game_engineRemoved_v1.assetlist` | The asset lists used to generate the bundles for version 1 of the game. | Keep these files in source control with the version baked into the file name. That lets you reuse them to generate delta patches for future game releases. |
| `EngineContent_v1_to_v2.assetlist`, `EngineContent_v2.assetlist`, `Game_engineRemoved_v2.assetlist`, `Game_engineRemoved_v1_to_v2.assetlist` | Asset lists to generate bundles for version 2 of the game. | Keep these files in source control with the version baked into the file name. That makes them easy to reuse for generating delta patches in future game releases. |
| `Game_all_v1.assetlist`, `Game_all_v2.assetlist` | These asset lists are generated as an interim step toward the game bundle. An asset list comparison that subtracts the engine asset list's content trims them down into the "engineRemoved" asset lists in the previous row. | You may produce interim asset lists that never feed a bundle directly. Committing them as a historical record is fine, though they won't get reused down the line for generating delta patches. |
| `DeltaBetweenVersions.comparisonrules`, `Game_RemoveOverlappingEngineContent.comparisonrules` | The asset list comparison rules. One rule set generates the upgrade bundles between versions; the other strips assets in the engine asset list out of the game asset list. | Store comparison rules files in source control, so the same bundle creation process carries across every release. Versioning information stays out of the file name, since you're unlikely to need two versions at once. If you ever do, lean on your source control's history to retrieve the older version. |
| `GameBundleSettings.bundlesettings` | The settings used to generate the bundles. | Store bundle settings files in source control, so the same bundle creation process carries across every release. |
| `Game.seed` | The game's seed list. | Store your game's seed list in source control. As your game's content shifts, you'll add and remove seeds from it. Versioning information stays out of the file name, since needing two versions at once is unlikely. If you do, lean on your source control's history to retrieve older versions. |
| `Engine_v1.pak`, `Engine_v1_to_v2.pak`, `Engine_v2.pak`, `Game_v1.pak`, `Game_v1_to_v2.pak`, `Game_v2.pak` | The asset bundles generated for each release. | Hold onto your game content's packaged asset bundles, to use in your game's releases. You can store your game's packaged content in source control, but that's not optimal given these are large, binary files. We recommend a separate storage solution, such as Amazon S3, instead. |


Prerequisites: [owning What Is The Amazon Lumberyard Asset Bundler context](prerequisites-to-use-the-asset-bundler.md).
