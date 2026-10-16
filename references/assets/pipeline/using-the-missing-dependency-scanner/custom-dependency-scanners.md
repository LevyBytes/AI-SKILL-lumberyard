# Using the Missing Dependency Scanner: Custom Dependency Scanners

<a id="source-custom-dependency-scanners"></a>

The missing dependency scanning system lets you author specialized dependency scanners of your own. To match particular data types, build a custom scanner by inheriting from `SpecializedDependencyScanner`. Implement the functions it needs, then register your scanner with the `MissingDependencyScanner` by calling `RegisterSpecializedScanner`.

To control which scanners run against which files, change the call into `MissingDependencyScanner`'s `ScanFile` so it uses a different match type or forces a specific scanner.

Prerequisites: [owning Using the Missing Dependency Scanner context](taking-action.md).
