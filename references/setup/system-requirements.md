# System requirements: System requirements, Developer tools, Visual C++ redistributable packages

<a id="source-system-requirements"></a> <a id="source-system-requirements-1"></a> <a id="source-developer-tools"></a> <a id="source-visual-c-redistributable-packages"></a>

The sections below spell out the minimum system requirements Lumberyard needs for development. How much disk space and RAM you need depends on which options you pick while installing. With Lumberyard already installed, Lumberyard Setup Assistant can show the requirements for whichever tools and features you want in your Lumberyard development environment. Lumberyard Setup Assistant also explains how to install third-party software and SDKs on your machine. For more information, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-intro.md).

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
Incredibuild users: After you install, reinstall, or upgrade Visual Studio, the Incredibuild Agent might drop its settings or need updating. Once you've modified Visual Studio, double-check that your Incredibuild Agent is running. The steps to set the agent up correctly appear in [Compiling with IncrediBuild](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-extensions.md#waf-extensions-incredibuild).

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
