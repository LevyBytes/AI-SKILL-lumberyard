# Raw File Access In Lumberyard

<a id="source-raw-file-access-in-lumberyard"></a> <a id="source-raw-file-access-in-lumberyard-1"></a> <a id="source-the-fileiobase-virtual-class"></a> <a id="source-getting-an-instance-of-the-io-interface"></a> <a id="source-notes"></a> <a id="source-the-aliasing-system"></a> <a id="source-getting-the-path-of-an-alias"></a>

This page walks through reaching files in Lumberyard directly for special situations. Even so, working through the Lumberyard Asset system is the recommended path, and raw file access is seldom necessary. See [Working with the Asset Pipeline and asset files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-intro.md) for details.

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
+ Since the `FileIOBase` instance is built and set up as the engine starts, it's almost always on hand. It can examine `.pak` files as well as loose files on disk. See [The FileIO Stack](the-file-io-stack.md) later on for more.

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
