# Live Reloading and VFS: Live Reloading and VFS

<a id="source-live-reloading-and-vfs"></a> <a id="source-live-reloading-and-vfs-1"></a>

On PC, live reloading does without a virtual file system (VFS), since the PC running the game is presumably the one running the Asset Processor too.

Off PC, VFS becomes a requirement for live reloading, because otherwise assets would have to be pushed onto the game device with each reload, dragging in platform-specific costs and divergent asset pipelines. VFS gives every platform the same behavior through one workflow. For debugging, you can also turn VFS on for a PC and aim it at a remote Asset Processor to serve assets.

VFS is turned on through the `bootstrap.cfg` configuration file.

Game runtimes and all tools can talk to the Asset Processor over straightforward interfaces. That communication covers:
+ Being told when an asset has been built or has changed, so it can be reloaded where that's feasible.
+ Requesting that an asset compile right away, with the call held open until processing wraps up.
+ Requesting an asset's status, with the call held open until the answer is known.
+ Looking up where an asset's source file lives, given its asset ID.
+ Looking up the target asset ID, given a source file's name and path.

Not every asset type can live reload. When you're developing new asset types, keep these guidelines in mind:
+ As an asset loads, be ready to swap in a temporary asset while the real one compiles.
+ Should an asset turn up missing, query its status from the Asset Processor. That reveals whether it's genuinely gone or simply queued for processing, and the query also bumps the asset to the front of the queue.
+ If your asset is essential and can't live reload, fire off the blocking synchronous build request so it compiles right away. That promotes the asset ahead of the rest in the queue and holds the call open until compilation finishes.
+ When an asset comes back missing, hang onto the name that was originally requested.
+ Connect to the notification bus so you learn when assets change, then reload them as that happens.
