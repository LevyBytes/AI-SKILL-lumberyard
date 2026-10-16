# Tracking File Access: Tracking File Access, CVars, Where invalid access is defined, Exceptions, Resolving file access callstacks

<a id="source-tracking-file-access"></a> <a id="source-tracking-file-access-1"></a> <a id="source-cvars"></a> <a id="source-where-invalid-access-is-defined"></a> <a id="source-exceptions"></a> <a id="source-resolving-file-access-callstacks"></a>

You can keep tabs on invalid file reads that happen while a game is running. The `Invalid File Access` error fires whenever something tries to read or open files from a thread other than the streaming thread. Operations like these may trigger stalls, and those stalls can be quite severe.

**Note**
Logging covers only access attempts originating from the main thread and the render thread, and the whole feature is turned off in RELEASE builds.

### CVars

Different file-access tracking options are switched on through the console variables below.

**`sys_PakLogInvalidFileAccess`**

`1` (default):
+ Access is logged to `game.log`.
+ Generates a `perfHUD` warning.
+ The warning is displayed in red in the upper left corner of the screen.
+ A 3 second-stall in non-release builds is induced.

**`sys_PakMessageInvalidFileAccess`**
+ On the PC, a popup dialog appears the moment a file is accessed. From there you can break into the debugger or carry on.

### Where invalid access is defined

Which file-access attempts count as invalid is decided by how `ICryPak::DisableRuntimeFileAccess` is implemented to return true or false. You may have to adjust those points differently for single-player versus multiplayer games.

### Exceptions

So that files such as `game.log` can be ignored when tracking file access, create a `CDebugAllowFileAccess` instance within the scope that touches the file.

### Resolving file access callstacks

Any files you gather with `pak_LogInvalidFileAccess 2` still need their callstacks resolved. Doing that calls for the following tools out of the `XenonStackParse` folder in the `Tools` directory:
+ The `.pdb` files from the build
+ The `XenonStackParse` tool
+ The `ProcessFileAccess.py` helper script

To run `ProcessFileAccess.py`, lay out the directory structure like this:

```
<Root>
--> XenonStackParse
--> FileAccessLogs (this folder should contain the .pdb files)
------> Processed (this folder contains the output from XenonStackParse)
```

Launch `ProcessFileAccess.py` from inside the `FileAccessLogs` directory, since `XenonStackParse` looks in the working directory to find the `.pdb` files. The script makes a `Processed` folder and, within it, a file holding the resolved callstack for every one of the log files.
