# Level of Detail: Level of Detail

<a id="source-level-of-detail"></a> <a id="source-level-of-detail-1"></a>

Level of detail for fur rendering borrows much of its machinery from mesh level of detail.

With fur, the count of shell passes drawn drops off with distance. Cap the number of passes through the [console variable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-consolevariables.md) `r_FurShellPassCount`.

Where the shell-pass reduction kicks in depends on the mesh. That start distance comes from the mesh's **View distance multiplier** and **LOD distance ratio** parameters. Both live in the **Options** section of the [**Entity Inspector**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md) for a given [mesh](../mesh.md) or [skinned mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md). The cutoff distance, past which no fur shells draw at all, comes from the [console variable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-consolevariables.md) `r_FurMaxViewDist`.
