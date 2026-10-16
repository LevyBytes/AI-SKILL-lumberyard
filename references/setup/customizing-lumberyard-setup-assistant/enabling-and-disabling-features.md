# Customizing Lumberyard Setup Assistant: Customizing Lumberyard Setup Assistant, Enabling and Disabling Features, Adding New Third-Party SDKs

<a id="source-customizing-lumberyard-setup-assistant"></a> <a id="source-customizing-lumberyard-setup-assistant-1"></a> <a id="source-enabling-and-disabling-features"></a> <a id="source-adding-new-third-party-sdks"></a>

To adapt Lumberyard Setup Assistant to your project, edit the `SetupAssistantConfig.json` configuration file, found in the `\lumberyard_version\dev\Tools\LmbrSetup` directory. Whatever you set here takes precedence over the built-in default settings.

If you want sample configuration data to copy and paste into your own `.json` file, see the `SetupAssistantConfig.json.example` file, also in the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

Write your edits to the `SetupAssistantConfig.json` configuration file in the `\lumberyard_version\dev\Tools\LmbrSetup` directory. To confirm your edits are free of syntax errors — a stray missing comma, for instance — run the `SetupAssistantBatch.exe` file, located in the `\lumberyard_version\dev\Tools\LmbrSetup\Win` directory, from a command line window.

### Enabling and Disabling Features

Software and third-party SDKs can be turned on or off to match what your project needs. Within the `SetupAssistantConfig.ini` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory), remove the semicolon from a line to uncomment it and switch off the feature it names.

```
;just uncomment the SDKs you want to disable
;By default every SDK, software, and third-party plugin is enabled
[DisabledSDKS]
;boost="disabled"
;python="disabled"
;maya2013="disabled"
;maya2014="disabled"
;maya2015="disabled"
;max2015="disabled"
;photoshop="disabled"
;mysql="disabled"
```

### Adding New Third-Party SDKs

Beyond turning software and third-party SDKs on or off, you can edit the `SetupAssistantConfig.json` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory) to bring new third-party SDKs into your project configuration.

The `SetupAssistantConfig.json` file loads after the internal configuration file, so any third-party SDK entries you add there override and replace the matching internal entries. That lets you tailor the project configuration without a recompile.

**To add new tasks (capabilities)**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file to do the following:

1. Add the task(s) to the `Capabilities` section.

1. Revise the third-party SDKs so they carry the right tags.
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**To add third-party SDKs**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file to supply details for your third-party SDKs. See [SDK Fields](sdk-fields.md).
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**To remove existing third-party SDKs**

1. Close the Lumberyard Setup Assistant if it happens to be running.

1. Move to the `\lumberyard_version\dev\Tools\LmbrSetup` directory.

1. Edit the `SetupAssistantConfig.json` file and add a `remove` entry that reuses the same identifier.
**Note**
For a sample of how to lay out configuration data, see the `SetupAssistantConfig.json.example` file (in the `\lumberyard_version\dev\Tools\LmbrSetup` directory).

1. Reopen the Lumberyard Setup Assistant to view your changes.

**Note**
When you point to your code directory's destination, you may either use `$CODEFOLDERNAME$` or type the real name. The code directory — where third-party SDKs are expected — is given relative to the SDK root. You could, for example, set `CodeFolderName` to `myGame/A/b/c`.
