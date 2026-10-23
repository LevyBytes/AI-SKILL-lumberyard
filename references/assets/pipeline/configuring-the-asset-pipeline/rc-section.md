# Configuring the Asset Pipeline: RC Section

<a id="source-rc-section"></a>

Use the `RC` section to name files that the `rc.exe` program should process, or that should be copied as-is into the asset cache untouched. The `RC` section exists only for legacy RC modules and for declaring simple file copies into the cache.

What the `RC` section holds is a run of *recognizer descriptors*. Each one names a set of files (by glob or by pattern) along with what to do with them. Altering a recognizer's fields invalidates assets in keeping with the change you made.

**Important**
Since they don't touch the legacy `rc.exe` program, builders built as builder modules make no use of the `RC` section. Instead, they derive their configuration in code or read it from a custom config file. When you write your own `BuilderSDK` builder, leave the `RC` section alone.

The code block below lays out the syntax of the `RC` section.

```
[RC (recognizer name)]
; ---- Choose either pattern or glob. You cannot choose both.
pattern=(pattern to use to recognize these files)
glob=(glob to use to recognize these files)
params=(command line params/copy/skip)
(platformname)=(params)
lockSource=(true/false)
priority=(0...n) ; Higher numbers are more important.
critical=(true, false)
version=(0...n)
```

Each parameter and its options are laid out in the table below.

****

| `Parameter` | Description |
| --- | --- |
| pattern | A regular expression naming which files to process. Since regexes treat backslashes specially, double each one whenever you mean a literal backslash. |
| glob | A wildcard form, such as *.tif, that selects the binary glob files to process. |
| params | Three options are available for the `params` parameter. They are: the default parameters handed to `rc.exe` for this asset type; `copy`, which places the file in the cache unchanged without running `rc.exe` (the most common job type: most `[RC]` sections in the bundled `dev\assetprocessorplatformconfig.ini` set `params=copy`); and `skip`, which ignores the file type completely and is mostly useful in the `platformname` parameter. When the params, platform params, and tag params sections are all left out, `rc.exe` processes the file with its default options. Restrict processing to particular operating systems by giving `params` the value `skip` and then naming the platforms you want. Among the arguments you can hand `rc.exe` is `p` (for example `/p=pc`), which makes the program treat the asset as though it were the PC; pass whichever parameter fits the target platform. |
| (platformname)=(params) | Supplies parameters tied to one OS. Use the params parameter for defaults, then override them per operating system as needed through platformname=params. For instance, writing pc=/TEST replaces the PC defaults and passes /TEST to the rc.exe program.Can be `true` or `false`. When `true`, makes the job wait until it can secure an exclusive read/write lock on the source file. |
| (tagname)=(params) | Supplies parameters keyed to a tag, which generally win out over platform-keyed ones. As an illustration, the snippet that follows makes every platform fall back to the default parameters for `.tiff` files, yet any platform bearing the `server` tag is skipped.[RC tif] pattern=.*\\.tiff? server=skip |
| lockSource | The line below passes `/p=pc` to each `rc.exe` call: `server=/p=pc`. That lets the program handle assets like textures as though they were on the PC, even while it runs on the server. The default instead passes /p=server, which `rc.exe` might not understand. Where `lockSource` earns its keep is with applications that grab a file and then dribble data into it over time. If, say, a program takes a long while to write very large files, set `lockSource=true` so the asset isn't processed until that other application releases it. Because it sees little use and is generally expensive, reserve this parameter for cases where you truly have no other option. |
| priority | Sets a job's priority. A bigger number lifts the job higher in the queue. As a rule, give larger numbers to assets likely to be needed from the outset or that influence gameplay, so they compile sooner. `params` `copy` jobs carry a default priority of 1. |
| critical | Can be `true` or `false`. A critical job keeps the editor splash screen showing and holds the runtime's startup until every critical job is done. Flagging jobs critical guarantees they finish before the editor is permitted to start. Entire categories of assets can be marked critical. That helps with files consumed at startup, files that misbehave when not ready during bootstrap, or files that can't be reloaded live. Since critical jobs can delay the editor's first startup, going without them is always the better choice. Other routes include: building the editor or runtime so it can reload the asset live once compiled; or requesting an on-demand compile via the asset system bus, for which the public `CompileAssetSync` function is available. Browse the Lumberyard source code for examples. `params` `copy` jobs are critical by default. |
| version | Any versioning value you like. It defaults to 0. Raising the version number marks the named assets stale and triggers a rebuild. The `version` parameter is a handy way to force a rebuild of every asset of one kind. You might, for instance, adjust the compiler that builds some asset type. Then, once your `.ini` edits are committed, each worker that picks up the update automatically rebuilds its local copies of those assets. |


Prerequisites: [owning Configuring the Asset Pipeline context](platforms-section.md), [coupled procedure, setup or caveats 220–277](rc-recognizer-examples-and-overlapping-exclusive-rules.md).
