# Configuring Your Project For Virtual Reality, Previewing Your Virtual Reality Project, Using The Waf Artifacts Cache, Waf Commands And Options ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Configuring your Project for Virtual Reality; Previewing your Virtual Reality Project; Using the Waf Artifacts Cache; Waf Commands and Options; Debugging Waf; Waf Extensions; Waf File System.

## Configuring your Project for Virtual Reality

### Configuring your Project for Virtual Reality

Turn on virtual reality for supported head-mounted displays (HMDs) by adding one or more of the Virtual Reality gems offered in Lumberyard Editor. The gem(s) can go into new or existing projects. Add more than one and the system figures out on its own which HMD is plugged in, then runs the matching gem code to drive that specific HMD and any virtual reality (VR) controllers tied to it.

Supported HMDs include:
+ **Oculus** – Oculus Rift HMD
+ **OpenVR** – HTC Vive HMD

**Note**
The **NullVR** Gem lets you run your level through the HMD framework with no VR device attached, which comes in handy for VR graphics debugging. For more information about this Gem, see [NullVR Gem](gems-system-gem-nullvr.md).

**To add the Virtual Reality Gem(s)**

1. Open the **Project Configurator** by way of the **Lumberyard Setup Assistant**.

1. Pick the project you'd like to add the Virtual Reality Gem to, or spin up a new one, then click **Set as Default**.

1. Below the project name, click **Enable Gems**.

1. Type **VR** into the search tool, then turn on the **HMD Framework** Gem along with one or more of the Virtual Reality gems:
   + **Oculus**
   + **OpenVR**
   + **NullVR**
![[Image NOT FOUND]]

1. Click **Save**.

1. With the gem(s) enabled, you'll need to [build your project](game-build-intro.md) before they show up in Lumberyard Editor.

## Previewing your Virtual Reality Project

### Previewing your Virtual Reality Project

Any project with one or more of the virtual reality head-mounted display gems enabled can be previewed in virtual reality. While working inside Lumberyard Editor, slip on your head-mounted display and check the VR game live. Bear in mind, though, that this in-editor preview is just that—a preview—and won't reliably tell you how fast the application runs once it's outside the editor.

To measure how the game performs once it's outside Lumberyard Editor, [create a release build](asset-bundler-tutorial-release.md) and launch it standalone.

**To preview your virtual reality project**

1. Within Lumberyard Editor, find **VR Preview** on the bottom toolbar and click it.
![[Image NOT FOUND]]

1. Drop into game mode by either of these:
   + Press **Ctrl + G**
   + From the main menu, click **Game**, **Play Game**.

**To exit virtual reality preview mode**

1. Leave game mode by pressing **Esc**.

1. Click **VR Preview** when you're ready to return to the default PC game preview mode.

## Using the Waf Artifacts Cache

### Using the Waf Artifacts Cache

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

### Waf Pickle File

Information about Waf targets is kept in the Waf pickle file.

On a clean build, the Waf cache feature relies on a signature computed before `run()` is called to judge the task's runnable status. Yet shifts in node dependencies, outputs, or build environment can move that signature in the span separating the `run()` call from the `post_run()` call. Folding the cached Waf pickle file into the local Waf pickle file helps Waf pull the right dependencies for a task and land on a signature that matches the task signature from the cache.

These are the attributes the Waf pickle file carries.

****

| Attribute | Description | Type |
| --- | --- | --- |
| root | The node that represents the root of the file system. | Node. |
| node_deps | Implicit dependencies. | Dictionary mapping of a task-computed uid to nodes. |
| raw_deps | Implicit file dependencies that could not be resolved. | Dictionary mapping of a task-computed uid to any serializable type. |
| task_sigs | Signature of the tasks that are run. | Dictionary mapping of a task-computed uid to a hash that represents the task's signature. |
| azcg | Data for AzCodeGen tasks. | Dictionary mapping of a task-computed uid to a list of AzCodeGen saved data. |
| cached_engine_path | Engine path for the build that created the cached pickle file. | String |
| cached_tp_root_path | Third-party path for the build that created the cached pickle file. | String |

#### Loading Data from a Waf Pickle File

For the Waf artifacts cache to work, Waf has to hold the latest build pickle data from a cached pickle file and then merge it with the local build pickle data. When an entry keyed by the task `uid` shows up in both the local and cached data, the local one wins. If the merged data carries node instances from the cached build that can't be used in the current build, those node instances get rebuilt for the current build.

The workflow is laid out in the diagram below.

![[Waf pickle file data loading sequence]]

### Overriding the Task's `uid` and `env` Signatures

When the Waf artifacts cache runs across multiple machines with differing paths, the task's `uid` and `env` signature must not hinge on an absolute path. So with the Waf artifacts cache on, the way the task's `uid` and `env` signatures are computed is overridden and the absolute path is turned into a relative one.

### Executing Tasks

With the Waf artifacts cache on, it attempts to pull the target files from the cache ahead of running a task. On a cache miss or a hiccup during file transfer, the task gets run and its freshly built target files are then pushed up to the Waf artifacts cache after `post_run()` fires.

When the target files copy out of the Waf artifacts cache successfully, Waf bypasses the `run` function and calls `post_run()`. Because Lumberyard tailors the `run` and `post_run` functions per task type, it's able to update a task's dependencies, outputs, or build environment—which shifts the task's signature. Whenever that `run` function gets bypassed, the `post_run` function is where Lumberyard refreshes the task's dependencies, outputs, or build environment, keeping the signature consistent.

Take the `AzCodeGen` task as an example: while its `run` function executes, it revises the task's `INCPATHS` and spins up new linking tasks. Should that task's target output files come back from the cache successfully, its run function is bypassed, and Lumberyard instead leans on the `post_run` function to revise the task's `INCPATHS` and create those new linking tasks.

The workflow is laid out in the diagram below.

![[Waf artifacts cache task execution workflow]]

## Waf Commands and Options

### Waf Commands and Options

**Contents**
+ [Waf Configuration](#waf-configuration)
+ [Build Configuration](#build-configuration)
+ [Multiplayer Configuration](#waf-multiplayer-configuration)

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

### Build Configuration

Once Waf has been configured, the build command becomes available.

The syntax follows this pattern:

```
lmbr_waf build_platform_configuration -p spec
```

These are the commands and options you can use:
+ configure – Required ahead of every clean or build command. It loads all modules, configs, and project specs, then validates and prepares the cached working build Python file.
+ build_* – Compiles the named project spec for the named platform and configuration.
+ package_* – Produces a runnable package of the named project spec for the named platform and configuration on platforms that support it. Supported operating systems and devices include Android, iOS, and macOS.
+ deploy_* – Sends the named project spec for the named platform and configuration out to a remote device on supported platforms. Supported operating systems and devices include Android.
+ clean_* – Removes the intermediate and target files that were produced for a given platform and configuration.

Here is how you build release for Windows x64 against Visual Studio 2017:

```
lmbr_waf build_win_x64_vs2017_release -p all
```

**Note**
Running clean_* and build_* together amounts to a rebuild.

**Configure command options**

Command options can be supplied at build time, and when supplied they take precedence over whatever is set in the `user_settings.options` file. For more information, see [Project Configurator](waf-user-options-and-settings.md#waf-files-user-settings).

From a project spec, only the modules that work with each project configuration get built. When a spec defines a module that can be built only in debug or profile, that project is left out of compilation under performance mode.

**Project configurations parameters**

| Configuration | Asserts | Profiling | Optimization | Logging | Description |
| --- | --- | --- | --- | --- | --- |
| debug | Yes | All | Minimum | Yes | Slowest – Geared toward debugging, with asserts on, every profiling feature on, and logging on. |
| profile | No | All | Medium | Yes | Fast – Balances debugging against performance, keeping every profiling feature and logging turned on. |
| performance | No | Few | Maximum | No | Very fast – Runs close to release speed but leaves a few profiling features on; hard to debug; logging off. |
| release | No | None | Maximum | No | Fastest – Top performance; hardest to debug; no profiling features; logging off. |

**Build command project spec options**

| Spec | Platform | Configuration | Description |
| --- | --- | --- | --- |
| all | win_x64_vs2017, win_x64_vs2019, darwin_x64 | Debug, profile, performance, release | Spec that builds the engine, editor, plugins, and tools |
| game_and_engine | win_x64_vs2017, win_x64_vs2019, darwin_x64, linux_x64 | Debug, profile, performance, release | Spec that builds the engine together with the game project |
| dcc_plugins | win_x64_vs2017, win_x64_vs2019 | Debug, profile | Spec that builds the asset-pipeline tools |
| resource_compiler | win_x64_vs2017, win_x64_vs2019 | Debug, profile | Spec that builds nothing but the Resource Compiler |

**Build configuration options**

| Option | Description |
| --- | --- |
| --progress | Displays build progress, refreshing in real time. |
| --project-spec | Names the project spec to apply when cleaning or building the project. |
| --show-includes | Displays the includes for every compiled file. |
| --target | Names the target to build along with its dependencies. That target has to exist in the named project spec; if it doesn't, every target in the project spec gets built. |

**Command Chaining Options**

| Command | Option | Description |
| --- | --- | --- |
| build_* | ‑‑package‑projects‑automatically=(True | False) Automatically runs the package command after each successful build command, where available. The default is `True`. Supported platforms include Android, iOS, and macOS. The following example runs only the build command: lmbr_waf -p all build_android_armv8_clang_profile --package-projects-automatically=True |
| build_* package_* | --deploy-platform_root=(True | False) Automatically sends a deploy command to remove devices after each successful package generated, where available. Can be combined with --package-projects-automatically=True in a build command to chain all three commands. The default is `True`.Supported platforms include Android.*platform_root* example:android_armv8_clang => android (--deploy-android)The following example runs only the package command: lmbr_waf package_android_armv8_clang_profile --deploy-android=False The following command ensures that all three commands (build, package, and deploy) run:lmbr_waf -p all build_android_armv8_clang_profile --package-projects-automatically=True --deploy-android=True |

### Multiplayer Configuration

Building the dedicated server is a prerequisite for compiling any multiplayer information. That step yields a `Bin64.Dedicated` directory holding the dedicated server's binaries directory and its configuration files.

Compile the dedicated server by issuing the build command that matches your Visual Studio version:

```
lmbr_waf build_win_x64_vs2017_profile_dedicated -p dedicated_server
```

## Debugging Waf

### Debugging Waf

When the trouble you hit has nothing to do with configuration, the next move is to debug the Waf library internals. Getting a Python callstack generally means debugging within `\dev\Tools\Build\waf-version\waflib`.

PyCharm, a Python development IDE, lets you navigate to the offending file, drop a breakpoint, and press the bug icon to begin debugging. Be aware that running under PyCharm can slow execution down.

Indexing of files kicks off when you open the root directory. PyCharm lets you mark folders to leave out of the project structure, as the example image illustrates.

You can equally debug this the same way you would treat any native Visual Studio solution-based project. Right-click whichever project you intend to debug and choose **Set as Startup Project**. From there, carry on debugging in your usual way. Should a warning appear claiming the _WAF_ project is outdated while your own project is already current, click **No** rather than rebuilding.

### Troubleshooting

Debugging Waf gets awkward once you run several jobs at once (`--jobs=12`, for instance). Drop to `--jobs=1` to switch multi-threading off.

With IncrediBuild active, the debugger fails to hit every break point reliably. Turn IncrediBuild off while you debug Waf.

## Waf Extensions

### Waf Extensions

### Compiling with IncrediBuild

For larger projects, Waf can hand compilation off to IncrediBuild 8.0.1 or newer, enabling distributed builds across a network.

The right package for your operating system has to be installed:
+  **Windows** or **Android** – IncrediBuild for Make and Build or Accelerated Dev Tools

To check which package your machine has set up, run this command from `C:\Program Files (x86)\Xoreax\IncrediBuild`: `xgConsole.exe /QUERYLICENSE`

That produces output such as:

```
> xgConsole.exe /QUERYLICENSE

License details:
----------------
Registered to: My Game Company
Up to XX Agents allowed
Maintenance expires on XX/XX/XXXX

Packages installed:
-------------------
  - IncrediBuild for Make && Build Tools
```

****

| To do this | Run this at a command line |
| --- | --- |
| Enable or disable IncrediBuild builds | use_incredibuild Tells Waf to distribute and parallelize the build through incredibuild where it can. The incredibuild package type has to be named according to the platform. |
| Adjust the maximum number of parallel tasks | incredibuild_max_cores |
| Determine which IncrediBuild package is configured for your machine | xgConsole.exe /QUERYLICENSE |

For IncrediBuild to run, Waf depends on certain packages plus the Windows registry key settings shown below. Editing the registry requires launching `lmbr_waf.bat` in **Administrator** mode.

Modify the settings in the Windows registry under the following key:

`HKEY_LOCAL_MACHINE\\Software\\Wow6432Node\\Xoreax\\Incredibuild\\Builder`

**Registry Settings**

| Name | Value | Description |
| --- | --- | --- |
| MaxConcurrentPDBs | 0 | Controls how many files can be processed in parallel. This optimization is also useful for MSBuild. |

**To enable IncrediBuild**

1. Open the `user_settings.options` file located in `/_WAF_`.

1. Inside the `user_settings.options` file, beneath **[Incredibuild Options]**, carry out the following:
   + Set the **use_incredibuild** flag to **True**.

1. Save your changes.

**Note**
A Visual Studio install, reinstall, or upgrade can wipe the Incredibuild Agent's settings or leave it needing an update. Once you have changed Visual Studio, verify that your Incredibuild Agent is still running.

### Compiling with QT

Compilation of QT5 `.moc` Meta-Object-Compiler files is supported by Waf. Switch compilation of specific files on or off by attaching the `qt5` feature to your Waf Module (wscript) file and then listing the files you want compiled.

A Waf Module (wscript) file might look like the following:

```
# wscript relative path
QT_TO_MOC_FILES = [
    'MyQTFile.h',
    'MyOtherQTFile.h',
    ...
    ]

def build(bld):
    bld.CryPlugin(
        target      = 'MyQTPlugin',
        vs_filter   = 'Plugins',
        file_list   = 'file_list.waf_files',

features        = ['qt5'], # add the QT5 moc feature to this Waf module

)
```

## Waf File System

### Waf File System

Global configurations and project specs sit in the `_WAF_` directory at the project root. Settings for three particular build systems are split across three subfolders: `android`, `apple`, and `msbuild`. The specs that are defined reside in the `specs` directory.

Beyond what the `_WAF_` directory holds, more Waf settings appear in the root directory's `waf_branch_spec.py` file. Edit that file when you need to add support for further platforms or configurations.

Files in the Waf build file system fall into three categories:
+ Waf Module files (wscript)
+ Waf file list (*.waf_files)
+ Project and compilation files such as *.h, *.cpp, and so on

**Topics**
+ [Waf File Lists (*.waf_files)](waf-files-filelist.md)
+ [Waf Branch Spec (waf_branch_spec.py)](waf-files-branch-spec.md)
+ [Waf Projects File (project.json)](waf-files-projects-file.md)
+ [Waf Spec Files (*.json)](waf-files-spec-file.md)
+ [Waf Module Files (wscript)](waf-files-module-files-wscript.md)
+ [Waf User Options and Settings](waf-user-options-and-settings.md)
