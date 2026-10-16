# Raw File Access In Lumberyard: The FileIO Stack, Asynchronous Streaming

<a id="source-the-fileio-stack"></a> <a id="source-asynchronous-streaming"></a>

Meeting the demands of both the game client and the tools calls for more than one `FileIO` instance. These instances stack up, and file requests flow down through the stack as the diagram below shows.

![File access in local and remote scenarios]

How the **Either/Or** branch behaves comes down to whether the virtual file system (VFS) feature (`RemoteFileIO` in the diagram) is on. VFS pulls assets remotely from non-PC devices like [Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-configure-project.md#android-vfs) and [iOS](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-virtual-file-system.md), and it's required for [live reloading of assets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-live-reloading.md); without it, assets would have to be deployed straight onto game devices. VFS ships off by default. To switch it on, edit the `remote_filesystem` entry in the `\dev\bootstrap.cfg` configuration file, as below.

```
-- remote_filesystem - enable Virtual File System (VFS)
remote_filesystem=1
```

Since the VFS feature sits at a low level, file operations travel transparently across the network by way of the Asset Processor up to the layers above.

To route file requests through other systems, you can roll your own version of `FileIOBase` (or one of its derivatives such as `RemoteFileIO` or `LocalFileIO`). Swap the instance returned by `GetInstance` or `GetDirectinstance` for yours and the `FileIO` system runs through your layer instead. You can even build a stack of extra filters by replacing the instance with your own and having it call down into whichever instance was installed before it.

### Asynchronous Streaming

For asynchronous background streaming, reach for the `AZ::IO::Streamer` class rather than `FileIOBase`. `Streamer` uses `FileIOBase` under the hood but works with asynchronous semantics: you hand it data together with a deadline, and it parks the data in a buffer and tries its best to satisfy the request before that deadline arrives.

For more, see the code and comments in `\dev\Code\Framework\AzCore\AzCore\IO\Streamer.h`.
