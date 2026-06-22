# Raw File Access In Lumberyard

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

### Raw File Access in Lumberyard

This page walks through reaching files in Lumberyard directly for special situations. Even so, working through the Lumberyard Asset system is the recommended path, and raw file access is seldom necessary. See [Working with the Asset Pipeline and asset files](asset-pipeline-intro.md) for details.

Writing an `AssetHandler`-derived class to load assets means Lumberyard handles files for you at runtime. A handful of cases, though, call for lower-level file access while the game runs. Among them:
+ Reading raw configuration files from the deployment root at startup, before `.pak` files are mounted and ready.
+ Reaching files inside a `.pak` directly.
+ Reaching files at arbitrary spots on disk directly.
+ Streaming formats such as audio or video that play back without loading the whole file. This route typically uses middleware to play or capture audio, video, or vertex data, and most such systems expect you to supply file hooks for operations like `read`, `seek`, `tell`, `open`, and `close`. Here, direct file access can be simpler than wrapping the files as assets and driving them through `AZ::Data` systems.
+ Other legacy systems or middleware that demand direct file access and can't use `AZ::DataAsset` systems. Note, though, that for most middleware you can write a file-access shim describing how its files are reached.
+ Reading raw source files from places outside the asset cache. That only works for tools running inside Lumberyard Editor, because your game ships with the asset cache alone — so at runtime, loading raw source files from anywhere but the asset cache isn't possible.

The handful of times you must touch files directly are served by a few classes in the `AZ::IO` namespace, such as `FileIOBase` and `FileIOStream.`

### The FileIOBase Virtual Class

The API for reaching files is laid out by the pure-virtual base class `FileIOBase` (found at `\dev\Code\Framework\AzCore\AzCore\IO AzCore\IO\FileIO.h`). It's a straightforward blocking low-level file API, shown here:

```
class FileIOBase
{
...
    static FileIOBase* GetInstance();  ///< Use this to get a concrete instance of the API that follows.
...
    virtual Result Open(const char* filePath, OpenMode mode, HandleType& fileHandle) = 0;
    virtual Result Close(HandleType fileHandle) = 0;
    virtual Result Tell(HandleType fileHandle, AZ::u64& offset) = 0;
    virtual Result Seek(HandleType fileHandle, AZ::s64 offset, SeekType type) = 0;
    virtual Result Read(HandleType fileHandle, void* buffer, AZ::u64 size, bool failOnFewerThanSizeBytesRead = false, AZ::u64* bytesRead = nullptr) = 0;
    virtual Result Write(HandleType fileHandle, const void* buffer, AZ::u64 size, AZ::u64* bytesWritten = nullptr) = 0;
    virtual Result Flush(HandleType fileHandle) = 0;
    virtual bool Eof(HandleType fileHandle) = 0;
...
};
```

Alongside reading and writing, the `FileIOBase` class can locate files, create or remove directories, and read attributes. It also carries a directory aliasing system, described further on.

### Getting an Instance of the I/O Interface

Nearly every file operation begins by calling `GetInstance` to obtain an instance of the file I/O interface:

```
AZ::IO::FileIOBase::GetInstance()
```

### Notes
+ Each file operation on the `FileIOBase` class blocks.
+ Operations on `FileIOBase` act much like the C library's `fopen`, `fread`, and `fclose`, except they're 64-bit aware and cope with very large files.
+ Since the `FileIOBase` instance is built and set up as the engine starts, it's almost always on hand. It can examine `.pak` files as well as loose files on disk. See [The FileIO Stack](#file-access-direct-fileio-stack) later on for more.

**Note**
Because `.pak` files only come online after the application boots, any attempt to read data inside them before they're mounted will fail.

For more, read the code comments in `FileIO.h`.

### The Aliasing System

On top of the file functions above, the `FileIOBase` class supplies *directory aliases.* An alias is a prefix you prepend to a file name that points at a virtual directory for a `.pak` file or some arbitrary spot on disk.

**Note**
Always lean on the aliasing system when referring to files in the cache, and never hand-write absolute paths. Cache files might sit inside `.pak` archives or in unexpected places on mobile devices, where absolute path names can break.

### Getting the Path of an Alias

Call the `GetAlias` function to fetch the path an alias resolves to.

```
FileIOBase::GetAlias()
```

### List of Aliases

What follows describes how the directory aliases are used.

**`@assets@`**
Points at the asset cache. When no alias is given, this is the one assumed. Keep in mind:
+ Since `@assets@` is the default, code can load files by bare name (for example, `textures\MyTexture.dds`) without the asset system, sparing you from sprinkling `@assets@` throughout the code.
**Note**
When loading from the asset cache, don't prefix file names with `@assets@`. You only need an alias when you have to override the default behavior, and skipping it keeps code more readable and more portable.
+ During PC development, `@assets@` resolves to the `dev\Cache\<game_name>\pc\<game_name>` directory. After release it points to wherever your `.pak` files live (not the cache root that holds your configuration files).
+ Because asset processing can lock the asset cache, writing to it may trigger an assertion failure. Don't write files into the asset cache.

**`@root@`**
Marks where the root configuration files such as `bootstrap.cfg` reside. Keep in mind:
+ Although the `@assets@` cache can be a child of `@root@`, that isn't guaranteed, so don't count on it. Use `@root@` to load a root file; for assets, either skip the alias (since `@assets@` is the default) or use `@assets@`.
+ In development, `@root@` resolves to your `dev\Cache\<game_name>\pc` directory. In release, it's the root of your game distribution, where `bootstrap.cfg` lives.
+ Writing to the `@assets@` location triggers an assertion failure. Edit these files in your source `dev\` directory rather than in the cache.

**`@user@`**
Marks a writable directory that holds data across gaming sessions. Keep in mind:
+ The user isn't expected to wipe this directory.
+ On a PC, `@user@` is the `dev\Cache\<game_name>\pc\user` directory.
+ On other platforms and devices, `@user@` can land elsewhere, and some mobile operating systems limit where apps may write.

**`@cache@`**
Marks a writable directory for temporary data, which the user is free to clear whenever.

**`@log@`**
Marks a writable directory for diagnostic logs.

### Code Examples

A. The example below opens a file in the assets directory.

```
using namespace AZ::IO;
HandleType fileHandle = InvalidHandle;
// Because @assets@\config\myfile.xml is desired, an alias doesn't have to be specified.
// All files in the @assets@ alias are always lowercase. This removes concerns about
// case sensitive environments.
if (FileIOBase::GetInstance()->Open("config/myfile.xml", OpenMode::ModeRead|OpenMode::ModeBinary, fileHandle))
{
    // Open succeeded. Use other API operations of FileIOBase to perform operations with the handle. Remember to close the file!
    FileIOBase::GetInstance()->Close(fileHandle);
}
```

Thanks to the aliases at work above, the `config\myfile.xml` file is located even when it lives inside a `.pak` file.

B. The example below opens a file in the log directory and appends log lines to it.

```
using namespace AZ::IO;
HandleType fileHandle = InvalidHandle;
// In this rare case, you want to write to a file in the @log@ alias,
// so the file name must be specified.
// Because you're writing a file to a non-@assets@ directory, it can contain case.
if (FileIOBase::GetInstance()->Open("@log@/gamelog.txt", AOpenMode::ModeAppend|ModeText, fileHandle))
{
    // Open succeeded. Use other API operations of FileIOBase to perform operations with the handle.
    FileIOBase::GetInstance()->Close(fileHandle);
}
```

Within the `AZ::IO` namespace, the `FileIOStream` class closes a file automatically once it leaves scope and exposes it through a `GenericStream` interface. That gives compatibility with systems like the streamer and serialization systems, which expect generic streams.

### Tools-Only Aliases

The aliases below apply solely to editor tools.

**`@devroot@`**
Marks the `\dev\` directory of your source tree, home to files like `bootstrap.cfg`. The Asset Processor consumes these and deploys them into the cache that `@root@` points to.

**`@devassets@`**
Marks your game project's assets directory within the source tree. It holds uncompiled source such as `.tif` or `.fbx` files, not the compressed `.dds` files or other assets a game normally consumes. Keep in mind:
+ `@devassets@` makes a sensible default starting point for a file-open dialog that asks where to save a new file.
+ Since existing files may reside in a gem, don't save them under `@devassets@`. Instead, have your editor note a file's location when it opens, then write the file back to that original spot.
+ Because not every source file lives in `@devassets@` (many sit in gems), don't try to round up all source files by scanning that location.

### The FileIO Stack

Meeting the demands of both the game client and the tools calls for more than one `FileIO` instance. These instances stack up, and file requests flow down through the stack as the diagram below shows.

![File access in local and remote scenarios]

How the **Either/Or** branch behaves comes down to whether the virtual file system (VFS) feature (`RemoteFileIO` in the diagram) is on. VFS pulls assets remotely from non-PC devices like [Android](android-configure-project.md#android-vfs) and [iOS](ios-virtual-file-system.md), and it's required for [live reloading of assets](asset-pipeline-live-reloading.md); without it, assets would have to be deployed straight onto game devices. VFS ships off by default. To switch it on, edit the `remote_filesystem` entry in the `\dev\bootstrap.cfg` configuration file, as below.

```
-- remote_filesystem - enable Virtual File System (VFS)
remote_filesystem=1
```

Since the VFS feature sits at a low level, file operations travel transparently across the network by way of the Asset Processor up to the layers above.

To route file requests through other systems, you can roll your own version of `FileIOBase` (or one of its derivatives such as `RemoteFileIO` or `LocalFileIO`). Swap the instance returned by `GetInstance` or `GetDirectinstance` for yours and the `FileIO` system runs through your layer instead. You can even build a stack of extra filters by replacing the instance with your own and having it call down into whichever instance was installed before it.

### Asynchronous Streaming

For asynchronous background streaming, reach for the `AZ::IO::Streamer` class rather than `FileIOBase`. `Streamer` uses `FileIOBase` under the hood but works with asynchronous semantics: you hand it data together with a deadline, and it parks the data in a buffer and tries its best to satisfy the request before that deadline arrives.

For more, see the code and comments in `\dev\Code\Framework\AzCore\AzCore\IO\Streamer.h`.
