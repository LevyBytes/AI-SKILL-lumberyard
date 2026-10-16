# Waf Commands and Options: Waf Commands and Options, Waf Configuration

<a id="source-waf-commands-and-options"></a> <a id="source-waf-commands-and-options-1"></a> <a id="source-waf-configuration"></a>

**Contents**
+ [Waf Configuration](waf-configuration.md)
+ [Build Configuration](build-configuration.md)
+ [Multiplayer Configuration](build-configuration.md)

Any Waf-driven project build begins by running configure at the command line. Starting from the root directory, the configure command walks every wscript configuration file recursively and emits a Visual Studio solution file covering the whole project. An option is available that makes configure produce a solution file as part of that pass.

**Note**
As part of its run, the Waf script invokes Lumberyard Setup Assistant on its own, confirming the right third-party libraries are present and that the links needed to compile the game code, engine and asset pipeline, and editor and tools are set up.

### Waf Configuration

To run the Waf executable, run the following command at the `lumberyard_version\dev\` directory of your project:

lmbr_waf configure

Running this command steps through each of the Waf project configuration files and populates the project-specific settings into the Waf cache that later build commands rely on. It also reads the host environment to work out which platforms can be targeted for a build.

**Example**
Output produced by the lmbr_waf configure command looks like this:

```
[WAF] Executing 'configure'
Running SetupAssistant.exe...
--- Lumberyard Setup Assistant ---
SDK location: d:/lumberyard_engine/dev
Third party location: d:/lumberyard_engine/dev/3rdParty
Capabilities Available, [x] enabled  - [ ] disabled:
[ ] rungame - Run your game project
[ ] runeditor - Run the Lumberyard Editor and tools
[X] compilegame - Compile the game code
[X] compileengine - Compile the engine and asset pipeline
[X] compilesandbox - Compile the Lumberyard Editor and tools
[ ] compileandroid - Compile for Android devices
[ ] compileios - Compile for iOS devices
Successfully executed
[INFO] Configure "win_x64_vs2017 - [debug, profile, performance, release, debug_dedicated, profile_dedicated, performance_dedicated, release_dedicated]"
[INFO] Configure "win_x64_vs2019 - [debug, profile, performance, release, debug_dedicated, profile_dedicated, performance_dedicated, release_dedicated]"

[WAF] 'configure' finished successfully (10.335s)
[WAF] Executing 'generate_uber_files' in 'd:\ws\lyengine\dev\BinTemp'
[WAF] 'generate_uber_files' finished successfully (2.177s)
[WAF] Executing 'msvs' in 'd:\ws\lyengine\dev\BinTemp'
```

The settings that configure draws on live in the `user_settings.options` file, found in the `lumberyard_version\dev\_WAF_` subfolder. You can either open that file in any text editor or launch the Lumberyard Waf settings tool with this command:

```
     lmbr_waf show_option_dialog
```

Each time configure runs, it places Visual Studio solution and project files into the `dev\Solutions` directory by default. The generated solution file is named after the Visual Studio version it targets, for instance `LumberyardSDK_vs2017.sln`. The `user_settings.options` file lets you alter this behavior along with the solution directory and the solution name.

It is also possible to produce the solution files by hand, either with lmbr_waf msvs or with the version-specific lmbr_waf msvs_*2017*.
