# Resolving Missing Assets

<a id="source-resolving-missing-assets-using-the-asset-validation-gem-to-verify-seeds-asset-bundler-concepts-and-terms"></a> <a id="source-overview"></a> <a id="source-resolving-missing-assets"></a> <a id="source-resolving-missing-assets-1"></a> <a id="source-missing-product-dependencies"></a> <a id="source-finding-the-asset-reference"></a> <a id="source-finding-the-builder-to-update"></a> <a id="source-updating-the-builder-to-emit-the-dependency"></a> <a id="source-hardcoded-file-loads"></a> <a id="source-finding-the-file-load"></a> <a id="source-resolving-the-missing-asset"></a>

Once your Lumberyard game has been built and packaged, you'll want to check often that the packages hold every asset they call for. For how to check your asset bundles, see [Verifying that Bundles Contain Required Assets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-assets-verifying.md).

After you spot an asset that may be missing, you'll want to fold it back in so it stops being absent from the next bundled package of your game.

An asset gone missing from a bundle tends to fall into one of these buckets:
+ **A missing product dependency** – An asset that points at another asset yet never declared it as a product dependency, or whose referenced asset got dropped during the [asset list comparison process](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md).
+ **A hardcoded file load** – Assets pulled in by path or by asset ID straight from C++.
+ **A false positive** – An asset that looked missing from a bundle but actually goes unused. You might, for example, have an editor-only asset that seems absent yet is never loaded or used by your game's launcher.

Work through each of these possibilities in turn to fix the missing asset.

### Missing Product Dependencies

A missing asset may have come in as a reference from Lumberyard or from how your game code works with another asset. For those cases, emitting a fresh product dependency clears the problem up.

### Finding the Asset Reference

To pin down where the asset reference comes from, give these approaches a go:
+ Run the Asset Processor Batch's [missing dependency scanner](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-missing-dependency-scanner.md).
+ Debug the file load by means of these techniques:
  + Drop in breakpoints where you can
  + Sprinkle in extra `print` commands
  + Play with your game in various ways to learn what sets off the missing asset's load.

For a clue about where to begin debugging, keep in mind that the bulk of file loading passes through `lumberyard_version\dev\Code\CryEngine\CrySystem\CryPak.cpp` by way of `CCryPak::FOpen` and `CCryPak::GetFileData`. Dropping breakpoints there or adding debug logic (such as `printf` statements) can reveal what's kicking off the asset load you're chasing.

### Finding the Builder to Update

Hunt down the job that turns out the asset referencing your missing one. From there you can adjust that generated asset so it emits the missing asset as a product dependency. Where the generated asset comes from is plain when its file extension maps to a known builder.

When the source of the generated asset isn't plain, the asset database can give you the answer.

**To look up a job that generates an asset**

1. Within the **Products** table, look up the asset you're updating to emit a dependency. In the example below, a material is searched for with [DB Browser for SQLite] to dig through the asset database:
Illustration: Searching for an asset in the Products table. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-assets-resolving.md)).

1. Take the `JobPK` value over to the **Jobs** table and look it up, as shown here:
Illustration: Looking up a value in the asset database Jobs table. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-assets-resolving.md)).

1. Search your code base for the `JobKey` or `BuilderGuid`.

### Updating the Builder to Emit the Dependency

With the builder that emits the product lacking its dependency now identified, go update it. See [Declare Product Dependencies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) for more.

### Hardcoded File Loads

For missing assets stemming from hardcoded file loads, locate where the file gets loaded in code and then settle on a fix.

### Finding the File Load

These are the techniques we suggest for tracking a hardcoded file load down:

1. Setting breakpoints in code.

2. Adding more log messages to the code base.

3. Running a "find in files" search for strings tied to the missing asset.

See [Finding the Asset Reference](missing-product-dependencies.md), earlier on this page, for more.

### Resolving the Missing Asset

To clear a missing asset that comes from a hardcoded file load, weigh these options:
+ **Remove the hardcoded load** – By having the relevant builders emit assets as product dependencies, your seed lists end up with fewer files and grow easier to maintain.
+ **Add as seed** – When you can't or would rather not swap out the hard-coded asset load, add the referenced file to your game's seed list as a seed. Since that touches only data and skips a recompile, it's a useful move later in development and keeps code changes minimal. To learn how to add the referenced file to your game's seed list as a seed, see the [Lumberyard Asset Bundler Command-Line Tool Reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-command-line-reference.md).
+ **Use the Wildcard Dependency System** – If relative path loads or wildcard path loads are in play, declare the dependencies inside a dependencies file. The next section explains how.
