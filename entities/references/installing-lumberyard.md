# Installing Lumberyard, System Requirements, Creating The River Entity, Creating The Road Entity ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Installing Lumberyard; System requirements; Creating the River Entity; Creating the Road Entity; Advanced Water Volume Parameters; Using AZ Test Scanner.

## Installing Lumberyard

### Installing Lumberyard

**Download the latest version of Lumberyard Installer**

Earlier Lumberyard releases and their assets are available too, from the Amazon Lumberyard Downloads page.

**Note**
Confirm first that your machine meets Lumberyard's hardware and software requirements. For more information, see System requirements.

**Topics**
+ Using the Lumberyard Installer
+ Using GitHub to Download Lumberyard
+ Lumberyard Directories and Files

### Using the Lumberyard Installer

When the Lumberyard Installer runs, it unpacks the Lumberyard files and plants desktop and Start menu shortcuts for each of these:
+ Lumberyard Setup Assistant
+ Project Configurator
+ Lumberyard Editor

Got an existing Lumberyard project you'd like to upgrade? See Upgrading Lumberyard.

**Note**
If extraction throws file errors about `AssetProcessor.exe`, `AssetProcessor_temp.exe`, or `CrySystem.dll`, check whether your antivirus has quarantined them. Add exceptions for the affected files if it has.

**To use the Lumberyard installer**

1. Go to your download directory and launch the Lumberyard Installer executable: `LumberyardInstaller.exe`

1. **(Optional)** To put the install somewhere else, click **Options**; otherwise it lands at the default location, `C:\Amazon`.

1. On the installer's **Welcome** page, click **Install**.
**Note**
On occasion the Lumberyard Installer hangs and won't move forward. The only fix known so far is to kill the installer from the Windows Task Manager, reboot, and start the installation over.

1. Work through the instructions to finish installing.

1. When you reach the **Installation Successfully Completed** page, click **Launch Lumberyard Setup Assistant** to pull in the required third-party software and SDKs. For more information, see Running Lumberyard Setup Assistant.

### Using GitHub to Download Lumberyard

Every Lumberyard release lives on its own branch in GitHub. To grab Lumberyard, head to the Amazon Lumberyard page on GitHub.

### Lumberyard Directories and Files

Once Lumberyard is installed, its root directory holds the folders and files below:
+ `dev`
  + `_WAF_` – Files for the Waf build system.
  + `Bin64` – Holds the Resource Compiler's binaries along with its config files.
  + `Bin64vc141` – Holds the Visual Studio 2017 binaries along with their config files.
  + `Bin64vc142` – Holds the Visual Studio 2019 binaries along with their config files.
  + `Code` – Where the source files and solution files live.
  + `Editor` – Editor assets.
  + `Engine` – Engine assets.
  + `Gems` – Optional systems and assets.
  + `MultiplayerSample` – A multiplayer sample project showing how the new component entity system is used to put together a multiplayer game. For more information, see Multiplayer Sample.
  + `ProjectTemplates` – The empty template's config files, libraries, and scripts.
  + `SamplesProject` – Sample project. For more information, see Samples Project.
  + `Tools` – Plugins and third-party tools.
  + `engineroot.txt` – A system file that Lumberyard Setup Assistant needs.
+ `3rdParty`
  + The third-party software you need to run or build Lumberyard
  + `3rdParty.txt` – A system file other third-party tools read to verify the directory.

## System requirements

### System requirements

The sections below spell out the minimum system requirements Lumberyard needs for development. How much disk space and RAM you need depends on which options you pick while installing. With Lumberyard already installed, Lumberyard Setup Assistant can show the requirements for whichever tools and features you want in your Lumberyard development environment. Lumberyard Setup Assistant also explains how to install third-party software and SDKs on your machine. For more information, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](lumberyard-launcher-intro.md).

A machine that can run a modern real-time 3D game smoothly should be fine, but go over these specifics to make sure.

Lumberyard requires Windows 10.

**Lumberyard minimum hardware requirements:**
+ 3 GHz quad-core processor
+ 8 GB RAM
+ 2 GB VRAM DirectX 11 or later compatible video card
  + NVIDIA GeForce GTX 660 Ti with driver version 368.81 or later
  + AMD Radeon HD 8730M with driver version 16.15.2211 or later
+ 1366 x 768 px screen resolution
+ 60 GB of free disk space

**Note**
Choosing options in **Setup Assistant** to build the engine, editor, or tools raises the compilation requirement to 14 GB RAM.
A few advanced graphics features need a DirectX 12 or later compatible video card.
How much free disk space you need varies with the options you pick while installing Lumberyard.

### Developer tools

Lumberyard Editor and its tools run without any extra software. Creating new projects or tapping into Lumberyard's advanced development features, however, calls for a developer environment with Microsoft Visual Studio. These versions work:
+ (Recommended) Microsoft Visual Studio 2019 version **16.2.4** thru version **16.8.x**.
+ Microsoft Visual Studio 2017 version **15.9.14** thru version **15.9.x**.

**Note**
For any given Lumberyard release, the authoritative source for the lowest supported Visual Studio version lives in the file `dev\_WAF_\settings\platforms\platform.win_x64_vs2019.json`. Find the `vswhere-args` settings there. The first entry in the `default_value` range is the minimum version.

Individual developers can get Visual Studio Community edition from Microsoft at no cost. To learn more and to download and install Visual Studio Community, head to the [ Visual Studio Community] portal.

**Visual Studio 2017 and 2019 required features**
A standard Visual Studio install may leave out features Lumberyard depends on. Confirm that these Visual Studio features are turned on:

1. Launch the **Visual Studio Installer** from your download directory or the **Start Menu** if you've already installed Visual Studio.

1. If you've installed Visual Studio, choose **More - Modify** on the version of Visual Studio you'll use with Lumberyard.

1. On the **Workloads** tab:
   + Select **Game development with C++**.
     + In the **Installation details** panel on the right, select at least one **Windows 10 SDK**.
   + Select **Desktop development with C++**.

1. On the **Individual components** tab, under **Compilers, build tools, and runtime**, make sure that a **VC++ toolset** that corresponds to the installed version of Visual Studio has been selected:
   + If using **Visual Studio 2017**: Select at least one version of the **VC++ 2017 toolset**.
   + If using **Visual Studio 2019**: Select at least one version of the **MSVC v142 - VS 2019 C++ x64/x86 build tool**.
     + (Optional) To build with the Visual Studio 2017 toolset in Visual Studio 2019, select **MSVC v141 - VS 2017 C++ x64/x86 build tools**.

**Note**
Incredibuild users: After you install, reinstall, or upgrade Visual Studio, the Incredibuild Agent might drop its settings or need updating. Once you've modified Visual Studio, double-check that your Incredibuild Agent is running. The steps to set the agent up correctly appear in [Compiling with IncrediBuild](waf-extensions.md#waf-extensions-incredibuild).

**Note**
From Visual Studio 2017 onward, Microsoft ships updates far more often (sometimes weekly). Each Lumberyard release is validated against the newest Visual Studio build out during that release cycle.

### Visual C++ redistributable packages

During installation, **Lumberyard Installer** tries to fetch and set up the Visual C++ Redistributable packages it needs. That redistributable install can occasionally fail. Should a missing Visual C++ runtime `.dll` error surface while you run Lumberyard Installer, Lumberyard Setup Assistant, or Project Configurator, take these steps:

1. Confirm that the Visual C++ redistributable installers for Visual Studio 2012 and Visual Studio 2019 downloaded without trouble. You'll find the installers inside the matching **Visual Studio** directories under the `lumberyard_version\dev\Tools\Redistributables\` directory.

1. Should Lumberyard Installer have failed to download the Visual C++ redistributable installers for Visual Studio 2012 and Visual Studio 2019, grab the installers from Microsoft yourself.
   + [ Visual C++ Redistributable for Visual Studio 2012]
   + [ Visual C++ Redistributable for Visual Studio 2019]

1. Run both Visual C++ redistributable installers.

1. With the Visual Studio redistributables installed, attempt the Lumberyard installation once more.

**Note**
Redistributables for Visual Studio 2015 and 2017 ship inside the Visual C++ Redistributable for Visual Studio 2019 as well.

## Creating the River Entity

### Creating the River Entity

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

With the riverbed ready, the next move is to create and position the River entity.

As you go through this, you might see stretches of the river vanishing into the terrain. The **Align Height Map** step fixes that, stretching the terrain height to follow the river's path based on its shape and the **BorderWidth** parameter. For details on **BorderWidth** and the settings around it, see [River Entity].

**To create and place the River entity**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **River**.

1. Beginning at the head of the riverbed in your level, click out a chain of points that lay down the river's path.

1. Once you're finished, double-click at the riverbed's end.

1. Within the **Rollup Bar**, beneath **River Parameters**, choose **Align Height Map** to bring the terrain height in line with the river's path.

## Creating the Road Entity

### Creating the Road Entity

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Roads can be built and positioned with the Road entity, as follows.

While doing this, you might notice portions of the road sinking into the terrain. The **Align Height Map** step corrects this by stretching the terrain height to follow the road's path according to its shape and the **BorderWidth** parameter. For details on **BorderWidth** and the related settings, see [Road Entity].

**To create and place the Road entity**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **Road**.

1. Starting where the road begins in your level, click out a series of points that trace the road's path.

1. Once you're finished, double-click at the spot where the road should end.

1. Within the **Rollup Bar**, beneath **Road Parameters**, choose **Align Height Map** to bring the terrain height in line with the road's path.

## Advanced Water Volume Parameters

### Advanced Water Volume Parameters

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Water volumes carry the advanced parameters listed below.

**To set advanced Water Volume parameters**

1. On the **Objects** tab of the Rollup Bar, choose **Area**.

1. Beneath **Object Type**, choose **WaterVolume**.

1. Beneath **WaterVolume Params\Advanced**, adjust these parameter values as needed:
**FixedVolume**
Sends a ray straight down to find a 'vessel' entity, then 'spills' however much water you asked for into that vessel. With static entities, it tries to boolean-merge any nearby static that overlaps the first vessel (flag brushes that don't need this with **No Dynamic Water**).
**VolumeAccuracy**
The water level keeps solving until the resulting volume falls within this (relative) difference of the target volume (a value of 0 lets it run to a hardcoded iteration cap).
**ExtrudeBorder**
Pushes the border out by this distance. It helps especially when wave simulation is on, since waves can lift the surface and expose open edges that sit right on the vessel geometry.
**ConvexBorder**
Takes the convex hull of the border. Useful when the border would otherwise form multiple contours, which areas can't handle.
**ObjectSizeLimit**
Only objects whose volume tops this number join in water displacement (given as fractions of FixedVolume).
**WaveSimCell**
The cell size for wave simulation (0 means no waves). It can be switched on whether or not FixedVolume is in use.
**WaveSpeed**
Controls how "fast" the water looks.
**WaveDamping**
The standard damping.
**WaveTimestep**
You may have to lower this to keep things stable when you push speed to more aggressive values.
**MinWaveVel**
The sleep threshold for the simulation.
**DepthCells**
Sets how deep the moving water layer is (in WaveSimCell units). Bigger values make the waves more dramatic.
**HeightLimit**
Puts a hard ceiling on wave height (in WaveSimCell units).
**Resistance**
Controls how forcefully moving objects pass their velocity into the water.
**SimAreaGrowth**
When a shifting water level is likely to expand the area, the wave simulation grid should account for that from the start. This sets the expected growth as a fraction of the original size. With wave simulation off, the setting does nothing.

## Using AZ Test Scanner

### Using AZ Test Scanner

For executing the unit tests compiled into Lumberyard's libraries and executables, you can rely on the AZ test scanner. Because it discovers the libraries and executables on its own, the tool takes much of the manual effort out of testing. Developers also gain the freedom to concentrate only on whichever portions of Lumberyard matter to them.

Two pieces make up the AZ test scanner:
+ An AZ test runner executable that loads libraries to test and capture the test results
+ An AZ test Python module that performs the scanning and reporting functions

### Creating Unit and Integration Test Builds

By default, Lumberyard skips unit and integration tests during a build because including them grows the footprint of a game project. There is also the chance that test code disturbs performance in ways you do not expect. Whenever you want a component compiled together with its tests, a dedicated test variant exists that pairs with every configuration.

Producing a test build relies on the [Waf build system](waf-intro.md) exactly as a standard build does. What changes is simply appending `test` onto the platform. On Windows, any of the following commands will produce a test build:

```
// Build with tests using debug configuration. Outputs to the \Bin64vc141.Debug.Test folder.
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all

// Build with tests using profile configuration. Outputs to the \Bin64vc141.Test folder.
lmbr_waf.bat build_win_x64_vs2017_profile_test -p all

// Build with tests using debug configuration. Outputs to the \Bin64vc142.Debug.Test folder.
lmbr_waf.bat build_win_x64_vs2019_debug_test -p all

// Build with tests using profile configuration. Outputs to the \Bin64vc142.Test folder.
lmbr_waf.bat build_win_x64_vs2019_profile_test -p all
```

**Note**
Testing is limited to the Windows debug and profile builds. No other platform qualifies, and release builds are likewise excluded.

To learn how tests are authored, refer to [Writing Tests for AzTest](testing-aztest-writing-tests.md).

### Running Unit and Integration Test Builds

Once a test build finishes, you will find `AzTestRunner.exe` sitting in the `\Bin64vc141.Test` folder. Running tests directly through it is possible, but the better practice is to drive `AzTestRunner.exe` automatically through the test scanner.

There are two routes for invoking the scanner:
+ Include the AZ test module in your Python path: `python -m aztest`.
+ Use the `lmbr_test.cmd` script located in the Lumberyard `\dev` folder. This automatically includes the AZ test module in your Python path and sends all script parameters to the module.

In the next example the `lmbr_test.cmd` script is used. Although the scanner exposes many options, the single mandatory argument is which build directory to scan. The command below scans the whole test build:

```
// Scan entire test build and run all found tests
lmbr_test.cmd scan --dir Bin64vc141.Debug.Test
```

**Note**
A scan by default touches only libraries and leaves discovered executables alone. The reason is that an executable not configured to run tests will block the scanner until you manually close the application.

Three kinds of output files come out of the scanner, all of them written into whatever working directory the scanner was launched from:
+ The `aztest.log` file that contains a log of all test output
+ Several `.xml` files that contain the test results of each library and executable that has tests, time stamped by default
+ An `.html` file that contains a summary of the test results from the entire scan, time stamped by default

Below is the complete set of options:

By default the scanner executes unit tests only, since those run quickly and have no dependency on engine resources. When you instead want integration tests, pass the `--integ` flag to the scanner:

```
// Scan test build and run integration tests on CrySystem.dll
lmbr_test.cmd scan --dir Bin64vc141.Debug.Test --only CrySystem.dll --integ
```

**Note**
You will get the best outcome by running integration tests against one library at a time or against an allow list. A full-build scan can run for hours before it finishes.

****

| Option | Required? | Description |
| --- | --- | --- |
| --dir, -d | Yes | The directory to scan for tests. |
| --runner-path | No | Path to the AZ test runner executable (the default is to look in the directory specified by --dir). |
| --add-path | No | Adds path to system path before running tests; used for resolving library or executable dependencies. |
| --output-path | No | Sets the path for output folder prefix (the default is \dev\TestResults ). |
| --integ, -i | No | If set, runs integration tests instead of unit tests. |
| --no-timestamp | No | If set, removes the time stamp from output files. |
| --wait-for-debugger | No | If set, tells the AZ test runner executable to wait for a debugger to be attached before running tests. |
| --bootstrap-config | No | Path to a JSON configuration file for bootstrapping applications required by libraries. |
| --limit, -n | No | Sets a limit for the maximum number of modules to scan. |
| --only, -o | No | Sets a filter to run tests on only the specified library or executable name. |
| --whitelist-file | No | Path to a new line-delimited file used as an inclusion list. The new line-delimited file allows for regular expressions when matching. |
| --blacklist-file | No | Path to a new line-delimited file used as an exclusion list. The exclusion list takes precedence over the inclusion list. The new line-delimited file allows for regular expressions when matching. |
| --exe | No | If set, causes the scanner to call executables for testing. (The default is to test only libraries.) |

You can also hand the scanner extra parameters that it forwards on to the testing framework itself. C++ unit testing in Lumberyard relies on GoogleTest and GoogleMock. Such parameters go directly on the scanner command line, as shown here:

```
// Scan CrySystem.dll and shuffle the test order before running
lmbr_test.cmd scan --dir Bin64vc141.Test --only CrySystem.dll --gtest_shuffle
```

Waf can chain the scanner in as well, letting a single command line both build the tests and execute them. The `run_tests` Waf command points the scanner at the folder from your most recent build. As an example:

```
// Build a debug test build and then run tests in it
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all run_tests
```

When you use `run_tests`, it targets the `\Bin64vc141.Debug.Test` folder for scanning on its own and applies the `all` inclusion option. Although `run_tests` is not required by the build step, it consistently lines up with the last build performed. Every scanner parameter can also be forwarded through with `--test-params`:

```
// Run tests on the last build with additional parameters (use quotes to capture as string)
lmbr_waf.bat run_tests --test-params="--no-timestamp"
```

When you want to build and test just a single module, the `--target` flag does that:

```
lmbr_waf.bat build_win_x64_vs2017_debug_test -p all --target CrySystem run_tests
```

### Including and excluding to filter tests

To screen out libraries and executables you have no interest in testing, the test scanner accepts include and exclude files. Without any filtering, every discovered test is run. Note that an excluded module is never tested, even when it also appears on the inclusion list.

Each list — include or exclude — is a new line-delimited text file describing which modules to scan. Because every line is read as a regular expression for matching, filtering modules with similar names or a shared directory is straightforward. An example file follows:

```
# List files directly (remember to escape backslashes in regex)
CrySystem.dll
rc\\ResourceCompilerPC.dll

# Match similar modules using regex (include all gem libraries)
Gem\..*\.dll

# Match all in a subdirectory using regex
EditorPlugins\\.*
```

The example below shows how to run the scanner with text files:

```
lmbr_test.cmd scan --dir Bin64vc141.Test --whitelist-file my_include_list.txt --blacklist-file my_exclude_list.txt
```

There is no cap on how many inclusion and exclusion lists you provide; the patterns from all of them merge into a single set. For instance:

```
lmbr_test.cmd scan --dir Bin64vc141.Test --whitelist-file include1.txt --whitelist-file include2.txt
```

For a standing include list, make a text file named `lmbr_test_whitelist.txt` and drop it in the build's root directory — the same place that holds `lmbr_test.cmd`. The matching default exclude list goes by `lmbr_test_blacklist.txt`. A default exclude list ships with the build already, covering known libraries that need no scanning.
