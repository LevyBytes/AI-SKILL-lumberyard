# Launching the Game Project: Launching the Game Project

<a id="source-launching-the-game-project"></a> <a id="source-launching-the-game-project-1"></a>

Compiling your game project yields an `.exe` file within Lumberyard's file system.

Open that executable to launch your project. Its directory and file name follow these conventions:

**`/dev/Bin64compiler.build mode/executable name.exe`**

Where:
+ `compiler`
  + `vc141` – Visual Studio 2017.
  + `vc142` – Visual Studio 2019.
+ `[ `build mode`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md)`
  + `Debug` – Built in debug mode.
  + (None) – Built in profile mode.
  + `Performance` – Built in performance mode.
  + `Release` – Built in release mode.
+ `executable name` – The `executable_name` you set in your `[`project.json`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-projects-file.md)` file. That file name usually matches the project name.

Suppose, for example, your project used this configuration:
+ Compiler: Visual Studio 2017
+ Build mode: `debug`
+ Executable name: `SampleProjectLauncher`

Your directory and file name would then come out as:
+ `lumberyard_version/dev/Bin64vc141.Debug/SampleProjectLauncher.exe`
