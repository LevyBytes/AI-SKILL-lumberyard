# Debugging Asset Processor: Clearing the Cache

<a id="source-clearing-the-cache"></a>

If you're a game artist hitting trouble with Asset Processor, a corrupt cache could be behind it. When that's the case, delete your `Cache` directory. With the cache gone, restart Asset Processor and it rebuilds all your assets.

**Note**
If your work is engineering fresh BuilderSDK-based builders, holding off on deleting the cache is the recommended course.

**To delete the Asset Processor cache**

1. Quit Asset Processor.

1. Head to the `lumberyard_version/dev/Bin` directory.

1. Delete the `Cache` directory.

1. Restart Asset Processor to rebuild all assets.


Prerequisites: [owning command, object or section context](viewing-asset-processor-log-files.md).
