# Waf Branch Spec Waf Branch Spec Py, Waf File Lists Waf Files, Waf Projects File Project Json, Waf Spec Files Json ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Waf Branch Spec \(waf\_branch\_spec\.py\); Waf File Lists \(\*\.waf\_files\); Waf Projects File \(project\.json\); Waf Spec Files \(\*\.json\); Using the Waf Build System; Launching the Game Project; Waf Supported Operating Systems and Compilers.

## Waf Branch Spec \(waf\_branch\_spec\.py\)

### Waf Branch Spec (waf_branch_spec.py)

At the very top of the Waf build system's configuration hierarchy sits `waf_branch_spec.py`. It declares the operating systems and configurations made available to every project and spec.

What follows is a sample `waf_branch_spec.py` file; the per-value explanatory comments have been pulled out and expanded in the table after it:

```
##############################
# Global constants
##############################
BINTEMP_FOLDER = 'BinTemp'
WAF_FILE_GLOB_WARNING_THRESHOLD = 1000
CACHE_FOLDER = 'Cache'

LMBR_WAF_VERSION_TAG = "9AC1223C-C4C9-4F7B-87E8-C06BC2343C6E"

ADDITIONAL_COPYRIGHT_TABLE = {
}

ADDITIONAL_WAF_MODULES = {
}

ADDITIONAL_SEARCH_PATHS = [
]
##############################
```

These are the global values that the waf_branch_spec.py file controls:

**Global values**

| Value | Description |
| --- | --- |
| `ADDITIONAL_COPYRIGHT_TABLE` | (Optional) Stamp a company name and copyright into the generated binaries by adding a name-value pair here. Example: `ADDITIONAL_COPYRIGHT_TABLE` = { 'MyCompany' : 'Copyright (c) MyCompany' } You also have to put 'copyright_org' into either your `project.json` or your wscript module definition file. Project.json example: "copyright_org": "MyCompany" Wscript module example: bld.CryEngineModule( ... copyright_org = 'MyCompany' ... ) |
| `ADDITIONAL_SEARCH_PATHS` | (Optional) Hand the WAF build extra paths to search. Aliases like @ENGINE@ and @PROJECT@ stand in for the engine and project roots. |
| `ADDITIONAL_WAF_MODULES` | (Optional) Give a table of further modules for WAF to load. Its format is `'Key' : [ 'Module list' ]`, where `key` is the directory path for a set of WAF modules and `module list` names the WAF python modules to load into the build system, comma-separated and relative to the directory the key points at. Example: `ADDITIONAL_WAF_MODULES` = { 'Tools/Build/custom_build' : [ 'custom_a.py', 'custom_b.py:win32' ] } Here 'custom_a.py' loads on every platform while 'custom_b.py' loads on win32 platforms alone. Keep in mind that the methods the modules expose have to carry the right decorators, since they're typically invoked by command context rather than through ordinary python imports. |
| `BINTEMP_FOLDER` | The subfolder beneath the project base where WAF keeps all its intermediate and temporary files. |
| `LMBR_WAF_VERSION_TAG` | A version stamp (GUID) for lmbrwaf that flags when bintemp has to be cleaned. Bump this number only when a change in WAF handling makes it impossible to track stale intermediate files left by the WAF change. Set it to None to skip the bintemp cleaning check. Treat changing it as a last resort: when WAF changes don't touch how intermediate or generated files are produced or tracked, there's no reason to wipe BinTemp |
| `WAF_FILE_GLOB_WARNING_THRESHOLD` | Sets, as a file count, the warning threshold reached during waf_file [globbing](waf-files-filelist.md#waf-files-filelist-file-globbing). |

## Waf File Lists \(\*\.waf\_files\)

### Waf File Lists (*.waf_files)

Standard Waf names the source files to compile straight up, as a list passed to the `Source` keyword. That plain file list, however, leaves out support for these Lumberyard features:
+ **Uber Files**

By bundling several files into one compilable unit, uber files speed up builds and shrink the resulting binaries. Combining every file cleanly isn't always achievable without editing source code, though, so the `.waf_files` file list gives you a way to group files yourself and steer clear of collisions.
+ **Visual Studio Filters**

The `.waf_files` mechanism additionally lets you spell out which source files belong to a given Microsoft Visual Studio filter. Because Visual Studio's solution explorer doesn't always mirror the on-disk files and folder layout accurately, it relies on filters. In Lumberyard there are situations where several projects draw on a shared pool of source code that sits outside any one project directory. Being able to set filters manually is what lets Lumberyard keep that sharing intact.

Source-file paths written inside a `.waf_files` file are taken relative to the `.waf_files` file's own location. You may also point [aliases](waf-third-party-library-configurations.md#waf-third-party-library-configurations-using-aliases) at third-party directories for the case where a third-party library ships as source code.

### File Structure

There are three levels to how a `.waf_files` file is organized:
+ **Level 1 – Uber file grouping**

With uber files turned on for a build, Waf reads this dictionary of uber-file-name keys to build the uber files, each one merging the files named in its group. Since uber files apply only to C++ source, every uber file name must carry a C++ source extension (`.cpp` or `.cc`, say) and must be unique across the list.

Level 1 key names can also include the following special key words:
  + **none** – Files placed under `none` stay out of every uber file, even when uber mode is on.
  + **auto** – Files here are merged into uber files automatically, bounded by a configured uber-file size limit.
+ **Level 2 – Visual Studio filter specification**

This dictionary's key names map to the directory filters that Waf generates in the Visual Studio projects. A key supports a path-style value using '/' delimiters, letting you lay out directory structures for the filter. When the source files should land at the project's root level in Visual Studio, the reserved key name `Root` applies.
+ **Level 3 – List of source files**

Under each Visual Studio filter key name goes the list of source files, given relative to where the `.waf_files` file lives. Waf file lists support file globbing as well. See the File Globbing section in this topic for details.

### Using Uber Mode

You turn uber mode on through the `use_uber_files` attribute in the `user_settings.options` file, like so:

```
use_uber_files = False
```

Once uber mode is on, Waf takes the Level 1 grouping data and assembles uber files to combine for compilation.

Keep these pointers in mind when deciding how to apply uber mode:
+ To skip uber-file creation and compile each file on its own, give the file group the value `none`.
+ To let Waf sort files into uber files for you, use `auto`.
+ To name a specific uber source file that gathers the source files, supply that uber source file's name.

The structure looks like this.

```
{
    "none": {
        "Source Files": [
           ...
        ],
     ..
     },
     "auto": {
        "Source Files": [
           ...
        ],
     ..
     },
     "my_uber_file.cpp": [
        "Source Files": [
           ...
        ],
     ..
     }
}
```

### Limiting the Uber File Byte Size

With `auto` in effect, Waf caps each uber file at the byte limit set by the `uber_file_size` attribute in the `user_settings.options` file, as below:

```
uber_file_size = 307200
```

### File Globbing

Source-file definitions accept a limited form of [ant pattern-based file matching], commonly called "globbing." It lets you collect related files by extension rather than naming each one. Switch globbing on by writing a globbing pattern in place of a file path in the source file. Some globbing examples follow.

```
{
    "none": {
        "Root": [
            "*.cpp"
        ],
        "Single": [
            "Single/*.cpp"
        ],
        "Nested": [
            "Nested/**/*.cpp"
        ]
    }
    ...
}
```

The example demonstrates these globbing patterns:

****

| Globbing Pattern | Description |
| --- | --- |
| *.cpp | Add all files with the .cpp extension in the current directory only. |
| Single/*.cpp | Add all files with the .cpp extension in the Source directory only. |
| Nested/**/*.cpp | Recursively add all files with the .cpp extension in the Source directory. |

### Custom Globbing Rules

Custom globbing rules are possible by handing the glob search a dictionary. The dictionary below, for instance, pulls in every file in the directory apart from those ending in `.res`:

```
{
    "none": {
        "Root": [
            {
                "pattern" : "**/*.*",
                "excl" : "*.res"
            }
        ]
    }
}
```

Dictionary specifications support the following keys:
+ **pattern** – (Required) The globbing pattern to apply to the search.
+ **excl** – An exclusion pattern to filter out of the results.
+ **maxdepth** – For a recursive search, limit the depth of the search.
+ **ignorecase** – Ignore case when using the globbing pattern.

### Globbing at Configure Time and Build Time

Since globbing costs a lot, running it across large file sets is discouraged. It can run either at configure time alone or at both configure and build time. Restricting it to configure time gives better build performance: the glob result captured during the last configure is reused. The trade-off is that newly added or removed files go unnoticed until the next configure. Running it at both configure and build time catches every file addition and removal on each build, but it is costly.

#### Enabling Build Time Globbing

Toggle build-time globbing on or off by setting the `enable_dynamic_file_globbing` attribute in the `user_settings.options` file to `True` or `False`, as shown below:

```
enable_dynamic_file_globbing = False
```

## Waf Projects File \(project\.json\)

### Waf Projects File (project.json)

Sitting in each game project directory, the `project.json` file holds data specific to that game project. The names defined here drive both the **enabled_game_projects** setting (`user_settings.options`) and the **--enable-game-projects** build parameter.

The layout of the `project.json` file goes like this:
+ **First level** – Stands for the project, keyed on its name
+ **Second level** – Holds the attributes you can configure per game project

A sample `project.json` file looks like this:

```
    "project_name"      : "SamplesProject",
    "product_name"      : "Samples Project",
    "executable_name"   : "SamplesProjectLauncher",
    "code_folder"       : "Code/SamplesProject",
    "modules"           : ["SamplesProject"],
    "project_id": "{D882E365-54D6-586E-BD78-2650F3057D49}",
```

These are the settings you can configure inside the `project.json` file:

**General settings**

| Value | Description |
| --- | --- |
| executable_name | Name of the built executable file. |
| modules | (List) Base modules for the game |
| product_name | Externally-facing name of the product |

The values below apply only beneath the **android_settings** key:

**Android settings**

| Value | Description |
| --- | --- |
| package_name | The Android application's package identifier. It drives generation of the project-specific Java activity class and feeds into `AndroidManifest.xml`. Has to use dot-separated format. Default: "com.lumberyard.sdk" |
| version_number | The application's internal version number. It populates the `android:versionCode` tag in `AndroidManifest.xml`. Default: 1 |
| version_name | A human-readable version number. It populates the `android: versionName` tag in the `AndroidManifest.xml`. Example: "1.2.3-beta" Default: "1.0.0.0" |
| orientation | The orientation you want for the Android application. It populates the `android:screenOrientation` tag in `AndroidManifest.xml`. Acceptable values are listed here:  Default: "landscape" |
| icons | A map of icon override path(s) for each screen DPI type. All entries require a path that is either relative to <engine>\Code<project>\Resources or an absolute resource path to the PNG image.  Available sub-options. For more information on Android screen DPI settings, consult the official Android documentation page   Example: "icons" :  { "default" : "AndroidLauncher/icon-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png", "xxxhdpi" : "AndroidLauncher/icon-xxxhdpi.png" }  Default: Empty |
| splash_screen | A map of splash screen override path(s) for each orientation and screen DPI type. All entries require a path that is either relative to <engine>\Code<project>\Resources or an absolute resource path to the PNG image. Available sub-options (orientation type). Available sub-options for each orientation type. For more information on Android screen DPI settings, consult the official Android documentation page   Example: "splash_screen" :  { "land" : { "default" : "AndroidLauncher/splash-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png" }, "port" : { "default" : "AndroidLauncher/icon-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png" } } Default: Empty |
| app_public_key | The application license key that Google Play hands out. Needed when you use APK Expansion files or other Google Play Services.  Example:   "MIIBIjANBgkqhkiG9w0BALuMbErYaRdAMIIBCgKCAQEAjvkl+K7rVASNkLExAmPlEoWwsxCX1vx7 uV3IIH5CQIZBRGT8KeYr6ThWlIPhSMKMImj7KxjdYcil8J0rwrVL3cmAYdMM+02ntnBEemGvRVOKx kDaFc5Fw6tJVv3SJ6UyjVtehB7tJupaYdfFe9SVhW0xJZu2YsZLuMbErYaRdrrgXU2Upr547mxuyE HJ7jG7YFVrQgxou1W/71QnExAmPlExi6mlsUJBFN4xADikNWZDlI70iHF6ZYyOspZCbVZ9DScN+D5 oS3KeY/KKd5WOU6BB8NmTY5VZVdUOd4VPRXrYMnRY7FjZJMPujLNvlrAJs5H/G+0wUTR4SI61AiGJ iQIDAQAB" Default: "NoKey" |
| app_obfuscator_salt | An application-specific salt used for (un)obfuscation with APK Expansion files Example: "`8d87473f5b24852836d6512abbd9e9b9869c208`" Default: "" |
| enable_obb_in_dev | Compels APK Expansion file mode on for non-release builds. Its value has to be "true" or "false". Default: "false" |
| use_main_obb | States whether the "Main" APK Expansion file gets used. This switch turns APK Expansion file mode on or off in release builds. Its value has to be "true" or "false". Default: "false" |
| use_patch_obb | States whether the "Patch" APK Expansion file gets used. This switch turns APK Expansion file mode on or off in release builds. Its value has to be "true" or "false". Default: "false" |
| enable_key_screen_on | Turns the screen wake lock on or off (the device stays awake while the application runs). Its value has to be "true" or "false". Default: "false" |
| rc_pak_job | Path to the RC job XML file that overrides the usual PAK-file generation done in release builds. The path has to be relative to *<lumberyard_version>*\Bin64\rc Default: "RcJob_Generic_MakePaks.xml" |
| rc_obb_job | Path to the RC job XML file that overrides the usual APK Expansion file generation done in release builds. The path has to be relative to *<lumberyard_version>*\Bin64\rc Default: " RCJob_Generic_Android_MakeObb.xml" |

## Waf Spec Files \(\*\.json\)

### Waf Spec Files (*.json)

Waf spec files let you state which modules a build configuration pulls in. Treat every setting as mandatory unless it is called out otherwise.

A spec normally lists every module needed to build a game project. These ship with the engine SDK in Lumberyard:
+ **`game_and_engine.json`** – Specs to build the sample game and engine
+ **`resource_compiler.json`** – Specs to build the Resource Compiler
+ **`pipeline.json`** – Specs to build the pipeline tools
+ **`all.json`** – Specs to build all projects

Here is a sample `*.json` file showing how a spec file is laid out:

```
{
    "description"           : "Configuration to build the my game",
    "visual_studio_name"    : "My Game",
    "comment"               : "This is meant to only compile tools on Windows.",
    "disable_game_projects" : true,
    "platforms" : ["win"],
    "configurations" : ["debug","profile"],

"modules" :
    [
        "AzCore",
        "AzFramework",
        "AzToolsFramework",
        "GridMate",
        "LuaIDE",
        "Profiler"
    ]
}
```

**Note**
With the `disable_game_projects` keyword set, the games named in the `project.json` file are left uncompiled. It defaults to false, so by default the specs do compile the game projects.

### Platform-specific Entry Values

The entry values in the table can be aimed at chosen platforms and/or configurations. A spec might, for example, build particular modules for win_x64, or build different modules under certain configurations.
+ **modules** – Includes in the build all modules defined by this key, regardless of platform and configuration.
+ **win_x64_modules** – Includes in the win_64 build all modules defined by this key, regardless of configuration.

Lists that overlap get merged into one list according to the build command.

### Spec File Format Specification

A JSON-based spec file is, in general form, a dictionary of keyword values. The keywords you can use and what each means are listed in the table below.

****

| Keyword Value | Description |
| --- | --- |
| comment | Extra comments you want to add to the spec file. |
| configurations | The configurations this spec supports, given as a list. Put another way, the spec builds its listed modules only when the current configuration shows up in that list. It works as an AND against the platforms value. |
| description | A description of the spec file. |
| disable_game_projects | A flag marking that this spec's build leaves out the game projects defined in project.json. |
| platforms | The platforms this spec supports, given as a list. Put another way, the spec builds its listed modules only when the current target platform appears in that list. |
| platform_configuration_defines | [details available on the AWS documentation website] |
| visual_studio_name | The name of the generated Visual Studio solution, which sets this build spec apart from a build configuration. |

## Using the Waf Build System

### Using the Waf Build System

Lumberyard adopts the Waf build system so you can move between different build pipelines and so that only what's required gets built. Extensions such as automatic project generation, or a simple GUI, let you tailor the command-line base system to your project's needs.

Waf can be run through the following methods:
+ Command line window
+ Waf-generated, Visual Studio solution file. Alongside the projects named in the chosen project specs, Waf produces a Visual Studio solution file. When the same project appears in more than one spec file, only a single project file gets created to avoid duplicates. Waf reads the project specs to figure out the projects, project filters, and possible build configurations, and it reads the wscript files to identify each project definition.

**Note**
Waf works with the version of Python 3 that ships bundled with Lumberyard.

Bundled with Lumberyard is the [Project Configurator](configurator-intro.md), a standalone application through which you tell Waf which game templates and assets (Gems) belong in the game build.

**Topics**
+ [Waf File System](waf-files.md)
+ [Waf Commands and Options](waf-commands.md)
+ [Waf Supported Operating Systems and Compilers](waf-platforms-compilers.md)
+ [Waf Project Settings](waf-project-settings.md)
+ [Using the Waf Artifacts Cache](waf-artifacts-cache.md)
+ [Adding Third-Party Libraries](waf-adding-third-party-libraries.md)
+ [Creating Third-Party Library Configuration Files for Waf](waf-third-party-library-configurations.md)
+ [Waf Extensions](waf-extensions.md)
+ [Using Waf](waf-using-intro.md)
+ [Adding User Settings to Waf](waf-user-settings.md)
+ [Adding Qt 5 Content to Waf](waf-qt-content.md)
+ [Using Uber Files](waf-uber-files.md)
+ [Debugging Waf](waf-debug.md)

## Launching the Game Project

### Launching the Game Project

Compiling your game project yields an `.exe` file within Lumberyard's file system.

Open that executable to launch your project. Its directory and file name follow these conventions:

**`/dev/Bin64compiler.build mode/executable name.exe`**

Where:
+ `compiler`
  + `vc141` – Visual Studio 2017.
  + `vc142` – Visual Studio 2019.
+ [ `build mode`](game-build-intro.md)
  + `Debug` – Built in debug mode.
  + (None) – Built in profile mode.
  + `Performance` – Built in performance mode.
  + `Release` – Built in release mode.
+ `executable name` – The `executable_name` you set in your [`project.json`](waf-files-projects-file.md) file. That file name usually matches the project name.

Suppose, for example, your project used this configuration:
+ Compiler: Visual Studio 2017
+ Build mode: `debug`
+ Executable name: `SampleProjectLauncher`

Your directory and file name would then come out as:
+ `lumberyard_version/dev/Bin64vc141.Debug/SampleProjectLauncher.exe`

## Waf Supported Operating Systems and Compilers

### Waf Supported Operating Systems and Compilers

The operating systems and compilers Waf works with are covered in this topic. For more on supported configurations, see [Waf Commands and Options](waf-commands.md).

**Supported operating systems**

| Operating system | Build environment | Waf short name |
| --- | --- | --- |
| 64-bit Windows | MSBuild / Visual Studio 2017 | win_x64_vs2017 |
| 64-bit Windows | MSBuild / Visual Studio 2019 | win_x64_vs2019 |

Which compilers are supported depends on the build operating system, as listed below.

**Supported compilers**

| Compiler | Windows 64-Bit |
| --- | --- |
| MSVC 10.0 (Visual Studio 2010) | Yes (only for CryExport2014) |
| MSVC 11.0 (Visual Studio 2012) | Yes (only for CryExport2015) |
| MSVC 12.0 (Visual Studio 2013) | Yes (except for CryExport2014 and CryExport2015) |
| MSVC 14.0 (Visual Studio 2015) | Yes (except for CryExport2014 and CryExport2015) |
| MSVC 15.0 (Visual Studio 2017) | Yes (except for CryExport2014 and CryExport2015) |
| MSVC 16.0 (Visual Studio 2019) | Yes (except for CryExport2014 and CryExport2015) |
| Clang | No |
