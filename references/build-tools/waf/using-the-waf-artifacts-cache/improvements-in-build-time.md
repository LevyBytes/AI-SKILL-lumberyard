# Using the Waf Artifacts Cache

<a id="source-using-the-waf-artifacts-cache"></a> <a id="source-using-the-waf-artifacts-cache-1"></a> <a id="source-improvements-in-build-time"></a> <a id="source-supported-file-types"></a> <a id="source-limitations-and-notes"></a> <a id="source-waf-options"></a> <a id="source-deleting-state-artifacts"></a> <a id="source-how-the-waf-artifacts-cache-works"></a>

The Waf artifacts cache holds Waf-generated files. By stashing previously built artifacts and pulling them back whenever the task signature is unchanged, the cache cuts Waf build time. Lumberyard computes that task signature from MD5 hashes of the task's run function, source file, dependencies, and build environment.

### Improvements in Build Time

For clean, non-incremental builds the Waf artifacts cache can shave off a lot of time. The table below lists typical build-time differences, in minutes, for packaging jobs.

****

| Operating System or Device | Clean Build Time Without Cache | Clean Build Time with Cache |
| --- | --- | --- |
| PC | 75 | 14 |
| macOS | 163 | 25 |

### Supported File Types

Where the ordinary compiler cache stashes only `.obj` files, the Waf artifacts cache stashes every file Waf produces. The extensions it covers are: `.h`, `.cpp`, `.json`, `.o`, `.obj`, `.inl`, `.inline`, `.rc`, `.res`, `.moc`, `.lib`, `.dll`, `.exp`, `.pdb`, `.manifest`, and `.exe`.

### Limitations and Notes

Bear in mind the following limitations and considerations regarding the Waf artifacts cache.
+ The Waf artifacts cache can be shared among several machines whose build paths differ. To retrieve files from it correctly, however, every build has to run the same compiler and linker version.
+ The Waf artifacts cache won't work with the `/Zi` compiler flag; use `/Z7` in its place.

Because the Waf artifacts cache operates at the Waf level rather than the compiler/linker level, the `/Zi` flag has the compiler emit a separate `.pdb` file alongside the `.obj` file. Since Waf can't know that `.pdb` file's name ahead of time, it can neither upload nor retrieve `.pdb` files. The `/Z7` flag instead folds the symbolic debugging information into the `.obj` file itself.
+ The compiler counts on the same compilation environment when a `.pch` file is in play, so caching precompiled headers across different workspace paths isn't supported. For more information, see [Precompiled Header Consistency Rules] in the Microsoft Visual Studio documentation.
+ With caching for different workspace paths turned on, builds with and without Waf artifacts caching end up with different task signatures. So running a build with the Waf cache and then a build without it forces everything to recompile.

### Waf Options

The Waf artifacts cache feature carries these Waf options:

**--artifacts-cache** – Takes a string giving the artifacts cache path. That path can be any directory on local disk or on a net share. Its default is the empty string (""). Leaving the option unset or empty means the artifacts cache goes unused.

**--artifacts-cache-restore** – When true, the task's target output files are copied out of the artifacts cache before the task runs. Defaults to false.

**--artifacts-cache–upload** – When true, the task's target output files are pushed to the artifacts cache once the task finishes. Defaults to false.

**Example**
The command below sets the artifacts cache path to `E:\waf_artifacts_cache` and restores artifacts from the cache on a cache hit. On a cache miss, it uploads the task's target output files to the artifacts cache once the task wraps up.

```
lmbr_Waf build_win_x64_vs2017_fullprofile -p all --artifacts-cache="E:\waf_artifacts_cache" --artifacts-cache-restore=True --artifacts-cache-upload=True
```

To build through Visual Studio, edit the `dev/_WAF_/user_settings.options` file to switch on the artifacts cache as in this example:

```
artifacts_cache = E:/artifacts_cache
artifacts_cache_restore = True
artifacts_cache_upload = True
```

#### Deleting State Artifacts

Run the `clean_stale_cached_artifacts` Waf command to clear stale artifacts out of the cache. The command takes these options:

**--artifacts-cache-days-to-keep** – How many days artifacts are kept before they count as stale.

**--artifacts-cache-wipeout** – When true, wipes every artifact from the cache.

**Examples**
The example below keeps artifacts in the cache location `E:\waf_artifacts_cache` for four days.

```
lmbr_waf clean_stale_cached_artifacts --artifacts-cache="E:\waf_artifacts_cache" --artifacts-cache-days-to-keep=4
```

The example below wipes every artifact from the cache location `E:\waf_artifacts_cache`.

```
lmbr_waf clean_stale_cached_artifacts --artifacts-cache="E:\waf_artifacts_cache" --artifacts-cache-wipeout=True
```

### How the Waf Artifacts Cache Works

The Waf cache feature works to make sure the right task `uid` and `env` signatures get used.
