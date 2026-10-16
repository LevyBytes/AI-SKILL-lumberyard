# Asset IDs and File Paths: Asset IDs and File Paths, File Path Aliases versus Asset IDs, Converting Asset IDs to Full Paths

<a id="source-asset-ids-and-file-paths"></a> <a id="source-asset-ids-and-file-paths-1"></a> <a id="source-file-path-aliases-versus-asset-ids"></a> <a id="source-converting-asset-ids-to-full-paths"></a>

Turn to this section if your work as a game engineer involves porting legacy game code or authoring fresh code and tools.

### File Path Aliases versus Asset IDs

Every file the game runtime reaches goes through an interface that lets file paths be aliased by name. For instance, the alias `@ROOT@` stands for the root directory holding the `bootstrap.cfg` file. To open a file sitting in the root directory, there's no need to navigate to that directory or fall back on the current working directory. Just pass the file name, like `@root@/filename.cfg`, and the various Lumberyard subsystems will resolve the alias correctly.

Among the other aliases on offer are these:
+ `@log@` – Holds forensic data: crash reports, logs, traces, performance dips, and unit-test output.
+ `@cache@` – Holds throwaway data that may be wiped anytime and isn't meant to survive.
+ `@user@` – Holds data meant to carry over between users. Be aware that certain operating systems may sync this to the cloud, as with user preferences.
+ `@assets@` – Where the asset cache lives. This one is the default when no alias is given, so you'll seldom need to spell it out.
+ `@devroot@` – Top of your development tree, home to the editable `engineroot.txt` file. Many game projects share this file, and the editor and other tools draw on it.
+ `@devassets@` – Top of your game's source asset directory, drawn on by the editor and tools.

Here are some examples of asset IDs:

```
textures/mytexture.dds
objects/rain/droplet.cgf
gamedata.xml
levels/mainlevel/mainlevel.xml
```

These next examples are file paths, not asset IDs:

```
@assets@/textures/mytexture.dds


@root@/system.cfg
C:\dev\mystuff.txt
\\networkdrive\somefile.dat
```

The example below is invalid because it wrongly assumes the asset cache shares the game's name and sits as a child folder under the root directory. That doesn't hold on every operating system:

****

| --- |
| @root@/GameName/textures/mytexture.dds |

When you reference assets at runtime, always go through the asset ID. Never put `@assets@` or the game name ahead of an asset ID, and never glue custom strings onto one. Think of an asset ID as immutable data pointing to a specific asset, not as a string. For instance, store `textures/mytexture.dds`, not `gems/rain/mytexture.tif`.

The `FileIO` interface, reachable through `gEnv->pFileIO`, can resolve aliased names into full paths should you need to feed an external disk-loading tool such as `Qt QFile()`. You should hardly ever need this at runtime. Going this route costs your system remote asset access and live reloading.

### Converting Asset IDs to Full Paths

When you write a new editor tool or port one over from a legacy system, hold onto the boundary between game code and editor code. Game code can't work with asset IDs, so fetching the game path or gluing game names onto path names is off-limits. Game code and game modules also lack any source control access, so leaning on the game to figure out where files belong won't work.

Instead, build your editor code so the editor is the one deciding where files get saved, and optionally loaded from, and so it talks properly to source control and the asset processing system. (The bookkeeping around version control and asset compilation belongs to the editor tool, never to the game.)

These utilities and guidelines are offered to smooth the way:
+ Keep nothing but asset IDs for every source asset. Say you're writing a file that points at other files; don't bake `C:\lumberyard_version\dev\MyGame\myasset.txt` into that file's data. Save the asset ID instead, namely `myasset.txt`.
+ When you're inside an editor tool, link against EditorCore and then proceed as follows:
  + `#include <PathUtil.h>`
  + Call `Path::FullPathToGamePath(string)` to convert any full path into a game asset ID automatically.
  + Call `Path::GamePathToFullPath(string)` to convert any asset ID into a full source asset name.
  + Call `Path::GetEditingGameDataFolder` to see where to save files that do not exist yet, such as for a **File Save** dialog.
+ If you are working in a new system that does rely on legacy systems, you can use an EBus, which has the same functionality as described above. For more information about the EBus, see [Event Bus (EBus)].
  + `#include <AzToolsFramework/API/EditorAssetSystemAPI.h>`
  + Call EBus messages `ConvertFullPathToRelativeAssetPath` and `ConvertRelativeAssetPathToFullPath` to convert back and forth.
  + Call EBus messages `GetAbsoluteDevGameFolderPath` to get the game directory for **File Save** dialogs. Use this only when you do not have an asset ID already, such as in the case of new files.

As a worked example, the steps below build a tool that lists every available asset of type `sprite`:

**To make a list of available sprite assets**

1. Lean on the `gEnv->pCryPak` file-finding functions to hunt down all asset IDs. Usually, since `@assets@` is assumed, only the directory name or extensions are required, though aliases are accepted.

1. With the asset ID list in hand, call `GamePathToFullPath` or `ConvertRelativeAssetPathToFullPath` to turn the list into full source names.

1. Show the appropriate name in the UI, whether the real source name or the output name.

1. To edit the file, check it out of source control by its source name.

1. To save the file, make sure you write to the source name and not the target name.

1. Once the asset compiler recompiles the asset, it notifies you with the asset ID. Be sure to compare the incoming name against this asset ID.
