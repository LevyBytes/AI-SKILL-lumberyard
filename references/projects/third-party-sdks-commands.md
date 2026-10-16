# ThirdPartySDKs Commands: ThirdPartySDKs Commands

<a id="source-thirdpartysdks-commands"></a> <a id="source-thirdpartysdks-commands-1"></a>

Using the `thirdpartysdks` commands requires that your workspace be set up first. Do that by running Lumberyard Setup Assistant and stepping through every part of the setup process.

The `thirdpartysdks` module handles the installation states of third party SDKs. By default these live in the `\3rdParty\` directory. Should you have set a different third party SDKs path in the `SetupAssistantUserPreferences.ini` configuration file, the module instead manages the SDKs there.

The `thirdpartysdks` module depends on the following:
+ `Engines` module
+ `Capabilities` module – Pulls down only those SDKs needed by the user-enabled capabilities.
+ `Packages` module
+ `SetupAssistantUserPreferences.ini` – Path given for the `SDKSearch3rdParty` property.
+ `SetupAssistantConfig.json` – Parses out which SDK the engine requires

The commands below let you manage Lumberyard third party SDKs.

**list**
Outputs a list of the SDKs named in `SetupAssistantConfig.json` along with their availability state.

```
lmbr thirdpartysdks list (-help)
```

**setup**
Downloads and configures all Lumberyard third party SDKs according to the capabilities you currently have selected. Software installs such as FBX or the Android SDK aren't supported.

```
lmbr thirdpartysdks setup (-only <sdk1,sdk2,sdk3>) (-3rdpartypath <path>) (-help)
  
- (-only) (list): Specify name(s) of specific SDKs to set up (comma separated).
- (-3rdpartypath) (string): Path to your third party folder. Defaults to path in SetupAssistantUserPreferences.ini.
- (-optionals) (flag): Flag to include optional sdks. Does not work if specifying specific sdks.
- (-help): Print help describing available commands/options.
```
