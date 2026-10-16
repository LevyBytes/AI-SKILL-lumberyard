# Customizing Lumberyard Setup Assistant

<a id="source-sdk-fields"></a> <a id="source-configuring-advanced-settings"></a> <a id="source-customizing-the-maya-environment"></a> <a id="source-updating-the-code-or-tools-location"></a>

The SDK fields below may be ones you need to fill in.

**identifier**
A one-word, lowercase-only string that uniquely names the SDK.

**remove**
When set to true, it deletes an existing entry. Removing an entry requires both the `remove` and `identifier` fields.

**name**
The SDK's display name. Custom SDKs may take any name, with no language restrictions.

**version**
The SDK's version.

**description**
A short summary of the SDK. Custom SDKs may carry any description, and UTF-8 is supported.

**detailedInstructions**
(Optional) Step-by-step guidance for obtaining and installing the SDK.

**tags**
The tags the SDK belongs to. To have an SDK run the game, for instance, give it the `rungame` tag.

**symlinks**
A list of symlink dictionaries covering every junction (symbolic link) to set up between the `3rdParty` directory and the code base. Each symlink takes this form:
+ `source` – Source directory, relative to the `3rdParty` directory.
+ `destination` – Destination directory, relative to the SDK root.
+ `exampleFile` – A file present in both the source and destination folders that confirms the link is valid.

### Configuring Advanced Settings

In its root element (a dictionary), the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) carries the configuration settings below:

**CodeFolderName**
Where the code directory sits, relative to the `Lumberyardroot.txt` file. Relative paths like `..` and `../..` work (use forward slashes), as do multi-part relative paths such as `code/mycode/stuff`.

**ToolsFolderName**
Where the tools directory sits, relative to the `Lumberyardroot.txt` file. It defaults to `Tools`, though you can give a relative folder such as `../tools`.

**RememberLumberyardRootFolder**
When true, it remembers the Lumberyard root the user browsed to between sessions. When false, it figures out the Lumberyard root automatically from the executable's location. It defaults to false.

**Remember3rdPartyFolder**
When true, it remembers the third-party directory the user browsed to between sessions. When false, it figures out the third-party directory automatically from the executable's location. It defaults to false.

### Customizing the Maya Environment

The Lumberyard Maya plugin lives in the `\Tools\Maya\Plugins` directory, while the MEL and Python scripts live in the `\Tools\Maya\script` directory. To switch on the Maya plugin functionality, Lumberyard Setup Assistant edits `Maya.ENV` and adds the variables your Maya configuration needs.

Should you run your own Maya tools alongside the exporter and pipeline tools Lumberyard supplies, you can use the `SetupAssistantConfig.json` file to feed your project-specific paths into the `MayaEnvironments` tag.

For sample configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

In the example that follows, `$TOOLSFOLDER$` is a macro that gets swapped out for the right tools directory. You may instead use relative paths, taken relative to the game project's root directory that holds `Lumberyardroot.txt`:

```
"MayaEnvironments" :
    [
    {
    "comment" : "an example entry showing how you can add a path to MAYA_PLUG_IN_PATH in maya.env",
    "identifier" : "MAYA_PLUG_IN_PATH",
    "paths" :["$TOOLSFOLDER$/maya/plugins"]
    },
    {
    "comment" : "an example entry showing how you can add paths to MAYA_SCRIPT_PATH in maya.env",
    "identifier" : "MAYA_SCRIPT_PATH",
    "paths" :["%DHTECH_SCRIPT_PATH%\\%DHTECH_GAME_PATH%","%DHTECH_SCRIPT_PATH%\\animation"]
    },
    ],
```

### Updating the Code or Tools Location

Should your project call for relocating the Lumberyard code or tools directory so it no longer lives in a subfolder named `Code` or `Tools` beneath the Lumberyard root, edit the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) to set the new directory location. Make sure that the new directory contains the `Lumberyardroot.txt` file.

Prerequisites: [owning Customizing Lumberyard Setup Assistant context](enabling-and-disabling-features.md).
