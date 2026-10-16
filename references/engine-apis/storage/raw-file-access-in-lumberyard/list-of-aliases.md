# Raw File Access In Lumberyard: List of Aliases, Code Examples, Tools-Only Aliases

<a id="source-list-of-aliases"></a> <a id="source-code-examples"></a> <a id="source-tools-only-aliases"></a>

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
