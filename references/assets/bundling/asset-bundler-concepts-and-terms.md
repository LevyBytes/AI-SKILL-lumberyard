# Asset Bundler Concepts and Terms: Asset Bundler Concepts and Terms

<a id="source-asset-bundler-concepts-and-terms"></a> <a id="source-asset-bundler-concepts-and-terms-1"></a>

The terms and concepts gathered below pertain to working with the Lumberyard Asset Bundler:

**Asset ID**
Every product asset gets an Asset ID. That identifier pairs the source asset's UUID with a sub ID, and the combination singles out one product uniquely. Sub IDs normally come from an asset builder. For a build to run correctly, they have to stay stable and stay mutually exclusive. Each product is meant to carry one unchanging, distinct sub ID. You'll find the Asset ID data structure defined in `dev\Code\Framework\AzCore\AzCore\Asset\AssetCommon.h`. See also **Source GUID**.

**Asset Browser**
Shipped as part of the Lumberyard Editor, the Asset Browser program surfaces the current state of your assets. It lets you navigate a set of assets — for instance, following which assets are already processed and which are still pending.

**Asset Bundle**
Grouping a set of product assets into a single compressed file gives you an asset bundle. You mount that bundle in a Lumberyard game so the assets can be loaded and used at runtime. Bundles take the form of `.pak` files, which adopt CryEngine's `.pak` format — a format much like `.zip`.
For more information, see [Creating a Custom Asset Builder](../pipeline/creating-a-custom-asset-builder/builder-resources.md).

**Asset List**
Information about product assets is held in an asset list, which the Asset Bundler generates. Part of that information is a per-asset fingerprint, combining a modification time with a file hash. You can produce an asset list from seed lists, from individual seeds, or by running comparison operations over other asset lists. The file extension for these is `.assetlist`. See also **Seed** and **Seed List**.

**Builder**
An asset builder is a C++ module tasked with transforming source assets into product assets. For instance, a texture builder might convert a source PNG into a product DDS file. Builders also emit metadata about both source and product assets, dependencies among it.
For more information, see [Creating a Custom Asset Builder](../pipeline/creating-a-custom-asset-builder/builder-resources.md).

**Copy Job**
A copy job is asset-processing work that copies a source asset into the cache without altering it. Two paths lead to copy jobs:
+ While authoring a builder. If that builder emits a source asset as its product, the Asset Processor copies the source into the cache.
+ When extra asset-processing rules are defined in `AssetProcessorPlatformConfig.ini`. Those added rules can carry copy jobs and serve to copy many file types into the cache.
The better practice is to author an Asset Builder for your assets so you can attach product dependencies. Adding copy jobs to `AssetProcessorPlatformConfig.ini` is easy, but later forgetting to update those files for dependencies is just as easy.

**Leaf Asset**
A product asset that nothing else among the product assets depends on earns the label "leaf." See also **Product Dependency**.

**Product Asset**
A product asset is the game content actually loaded and used in the runtime game. It's generated out of a source asset during asset processing via a builder, and it's commonly a modified take on the source — say, image content compressed and otherwise tuned for runtime. Product assets carry references to their product dependencies. See also **Source Asset**.
Run a game on the Lumberyard asset system and only product assets are reachable; the source assets aren't. That applies whether the game runs in the Lumberyard Editor or in a platform-specific launcher. Packaging a game with the Asset Bundler bundles product assets only. Product assets surface only out of the asset cache or out of asset bundles.
With slices, bear in mind that only dynamic slices work at run-time. Slices that aren't dynamic should be left out of bundles, product assets though they may be.
For more information about the asset life cycle, see [Working with the Asset Pipeline and asset files](../pipeline/working-with-the-asset-pipeline-and-asset-files.md).

**Product Dependency**
When one product asset references another product asset, you have a product dependency. At bundling time, the referencing asset and the referenced asset both belong in the bundle. The dependency forms by referencing the Asset ID of the product asset. See also **Source Dependency**.
Product dependencies matter mainly while packaging and bundling assets. Once they're set, bundling collapses to "ship game level 1 and everything it references." Picture a character spawned through a dynamic slice. The character has a model, the model has a material, and the material has a texture. Here the material won't work unless the texture loads, so the material carries a product dependency on the texture. The model won't work without the material loaded, so it carries a product dependency on the material. The character won't work without the model loaded, so the character's dynamic slice carries a product dependency on the model. When bundling, include the character and you can count on every dependency tagging along.

**Root Folder**
The root-folder concept comes down from CryEngine. On startup, a Lumberyard application brings up and initializes a collection of modules — code libraries — that back the application's gems. Legacy modules like `bootstrap.cfg` and `engine.cfg` load out of the root folder, while newer AZ modules load out of the assets folder.
For more information, see [Programming with Gems](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system.md).

**Runtime**
The runtime is the term for a standalone game. You can run it through a platform-specific launcher — a console, for example — or inside the Lumberyard Editor. A runtime leans on the Lumberyard asset system to reach only the product assets bundled with the game.

**Scan Folder**
During game runtime, scan folders get scanned for assets. You designate a set of scan folders in the `AssetProcessorPlatformConfig.ini` file, and they're defined as the Asset Processor starts. Once runtime is underway, you can't add, remove, or rename them.

**Seed**
A seed is simply a product asset that's been added to a seed list. Flagging a product asset as a seed can make bundling assets — or mounting them into a game runtime — more efficient. Seeds also help when you validate or debug an asset bundle, such as running "seed mode" in the Asset Validation Gem to trace asset dependencies. See also **Seed List**.

**Seed List**
A seed list is a `.seed` file that gathers a collection of seeds for the bundling system to drop into an asset list. Seed lists also serve as the basis for asset dependency charts. See also **Asset List File**.
For simple game packages, seed lists pair naturally with level files. Say your game has three levels: Levels 1 and 2 are production, the third is the development test level. You want to ship the game with the two production levels plus everything they reference. Using the Asset Bundler, you can create a `MyGame.seed` asset list file and then add your Level 1 and Level 2 product assets to it as seeds.

**Source Asset**
A source asset is a copy of an asset that hasn't yet been bound to any specific product. To work on one, you edit the source asset, then run an asset builder to turn out the product-specific instance. Writing edit-time code, you might need to reach editor-only product assets or source assets: when your logic actually edits a file, use the source asset; when it only reads the file, use the editor-only product asset in the asset cache. Source assets are kept in the source asset folder, usually under `dev\ProjectName\`.

**Source Dependency**
A source dependency arises when one source asset references another source asset. Each source asset lists its dependencies by referencing the ID of the source asset it needs. See also **Product Dependency**.
Broadly, source dependencies matter during edit-time content creation and while building out tools pipelines. They come up in these scenarios:
+ When an asset changes, every asset depending on it has to be updated.

No asset will process until all of the source assets it depends on have finished processing.
Take, for instance, working with models and materials, where model source assets depend on material source assets — yet the model's product asset needs no matching product asset for the material. Here the relevant material has to be generated before the model source asset, an FBX file, is processed into its product, a CGF file.

**Source GUID**
A source GUID serves to identify assets. It's generated by hashing the source asset file's path taken relative to the scan folder. The value is technically a UUID, though it's routinely called a GUID. See also **Asset ID**.
Source assets belong to a gem, and source GUIDs are unique inside a gem's set of assets. Source assets from different gems can end up with the same GUID when their relative path, file name, and extension all match. Reference a source GUID and the file from the highest-priority scan folder is what every query returns and what gets copied into the cache.

**Relative Paths**
Several Lumberyard tool operations accept relative paths as inputs. Relative paths come in two types:
+ Cache-relative paths – These tell various systems where pre-processed assets sit in your asset cache. Each Lumberyard tool that consumes cache-relative paths anchors them to a different subdirectory of the asset cache. For example, drop the platform and project from the absolute path `C:\Lumberyard\dev\Cache\SamplesProject\pc\samplesproject\levels\samples\advanced_rinlocomotion\level.pak` and the cache-relative path becomes `levels\samples\advanced_rinlocomotion\level.pak`.
+ Engine-root-relative paths – These name files located in directories under `C:\Lumberyard\dev\`. For example, an engine-root-relative path can express the location `C:\Lumberyard\dev\SamplesProject\textures\UIEditor_Sample\ButtonNormal.tif` as `SamplesProject\textures\UIEditor_Sample\ButtonNormal.tif`.
For more information, see [Asset IDs and File Paths](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-developers.md).
