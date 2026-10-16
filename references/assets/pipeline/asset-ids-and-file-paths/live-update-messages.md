# Asset IDs and File Paths: Live Update Messages

<a id="source-live-update-messages"></a>

When you're on a PC or connected to VFS, the Asset Pipeline's live update messages are yours to watch for, letting you reload assets as soon as those messages land.

To set that up, do the following:
+ `#include <IAssetSystem.h>`
+ Subscribe a listener to the `AssetSystemBus`. Subscribers connect by way of the CRC of the file extensions they care about. Search for `"AssetChanged"` to find examples scattered across various systems.

Here's an example: `BusConnect(AZ_CRC("dds")); // Be notified of all DDS file changes.`

The live reload notification you receive carries an asset ID. If you're inside a thread-sensitive module, consider queueing the request to handle later.

Prerequisites: [owning command, object or section context](file-path-aliases-versus-asset-ids.md).
