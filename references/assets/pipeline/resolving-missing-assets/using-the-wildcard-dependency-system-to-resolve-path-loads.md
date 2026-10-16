# Resolving Missing Assets

<a id="source-using-the-wildcard-dependency-system-to-resolve-path-loads"></a> <a id="source-false-positives"></a> <a id="source-removing-false-positives-from-missing-asset-scanning-results"></a>

As you [migrate](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-migrating.md) a Lumberyard project toward seeds, or toward emitting a dependency for each referenced asset, two situations stay beyond what seeds can cover: an optional relative path load and a wildcard path load. When a bundle drops an asset that loaded in one of those two ways, reach for wildcard dependencies to recover it.

For runtime systems that locate product files through path juggling or by scanning directories, track the dependencies by declaring them inside a `*_Dependencies.xml` file. The core engine's dependencies, for example, live in the `lumberyard_version\dev\Engine\Engine_Dependencies.xml` file. The format a dependencies file uses is:

```
<EngineDependencies versionnumber="1.0.0">
    <Dependency path="*.ent" />
</EngineDependencies>
```

Here `path` holds a relative path to a product file and relies on plain glob searching. An asterisk (`*`) stands in for any number of characters. Glob searches don't handle single-character wildcards. Whatever files turn up get recorded as dependencies.

Once you've added a new `*_Dependencies.xml` file, list an entry for the referenced file in a seed list so dependency tracking stays complete. The core `Engine_Dependencies.xml` file already sits in the default seed list.

### False Positives

Some assets and asset references serve only the editor or the launchers during development; they never reach release builds. So any asset that's missing from bundles yet goes unused in release builds can be treated as a false positive.

### Removing False Positives From Missing Asset Scanning Results

Once you've confirmed an asset goes unused in your release builds, the file tagging system lets you tag it so future scans skip over it. See [Using the File Tagging System to Include or Exclude Assets](../using-the-file-tagging-system-to-include-or-exclude-assets.md) for more.


Prerequisites: [owning Resolving Missing Assets context](missing-product-dependencies.md).
