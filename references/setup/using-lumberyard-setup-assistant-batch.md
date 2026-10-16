# Using Lumberyard Setup Assistant Batch: Using Lumberyard Setup Assistant Batch, Commands, Example Commands

<a id="source-using-lumberyard-setup-assistant-batch"></a> <a id="source-using-lumberyard-setup-assistant-batch-1"></a> <a id="source-commands"></a> <a id="source-example-commands"></a>

For server and build administrators who need a batch file that applies one consistent configuration across many machines, the command-line edition of Lumberyard Setup Assistant comes in handy.

The `SetupAssistantBatch.exe` executable lives in the `lumberyard version\dev\Tools\LmbrSetup\Win` directory, and it draws on the `SetupAssistantConfig.json` file to carry out its work.

The batch file can also create, enable, and disable capabilities and adjust your projects and gems. For more information, see Lmbr.exe.

**To use Lumberyard Setup Assistant Batch**

1. Open a command line window.

1. Move to the `Win` directory of your Lumberyard installation.

```
   cd lumberyard_version\dev\Tools\LmbrSetup\Win
```

1. Launch `SetupAssistantBatch.exe`, adjusting the commands to suit your needs. The list of commands appears below.

### Commands

****

| Command | Description |
| --- | --- |
| --help | Prints every command along with its description. |
| --3rdpartypath | Points the third-party directory at the supplied parameter. It defaults to the lumberyard_version\3rdParty directory. Should you relocate the third-party directory, be sure to move the 3rdParty.txt file as well. |
| --sdkpath | Points the Lumberyard SDK location at the supplied parameter. The command looks for a root that contains `Lumberyardroot.txt`. |
| --disablecapability | Turns off the capabilities you name. |
| --enablecapability | Turns on the capabilities you name. |
| --all | Turns on every capability. |
| --none | Turns off every capability. |
| --no-modify-environment | Stops Lumberyard Setup Assistant from altering your environment variables. |

### Example Commands

In the example below, the paths are set, every selected capability is cleared, and then the `rungame` capability is switched on.

```
setupassistantbatch.exe --3rdpartypath "d:\lumberyard_version\3rdParty" --sdkpath "d:\lumberyard_version\dev" --none --enablecapability rungame
```

**Note**
For the values tied to each capability, look at the `SetupAssistantConfig.json` file in the `lumberyard_version\dev` directory.

A successful run returns the exit code `0` from the program.

This next example switches off all capabilities and turns on only the compilation tasks — a setup typically used when hosting a build server:

```
setupassistantbatch.exe --none --enablecapability compilegame --enablecapability compileLumberyard --enablecapability compilesandbox
```
