# Adding a Build Module

<a id="source-adding-a-build-module-adding-3d-cloud-shadows-setting-cloud-shading-parameters-adding-weather-effects-"></a> <a id="source-overview"></a> <a id="source-adding-a-build-module"></a> <a id="source-adding-a-build-module-1"></a> <a id="source-creating-a-new-module"></a>

The Lumberyard Waf build system lets you author a custom build module. Predefined build modules give you a way to bring any plugin or shared library into the engine SDK for Lumberyard.

Out of the box, the Waf system supplies modules and methods that translate assorted keywords into Waf commands for building applications and shared and static libraries, and that also act as a project container for files. The `cryengine_modules.py` file holds functions that wrap those modules with extra keywords and logic, extending stock Waf into a system tailored to Lumberyard's needs. Beyond the standard Waf build capabilities, the functions across these modules add support for precompiled headers (`pch`), content file support (`.waf_files`), monolithic builds, uber files, and Microsoft Visual Studio (msvs) generation.

Building a module involves these steps:

1. Create the source folder and script

1. Create a basic wscript module

1. Create the `.waf_files` content file

1. Specify additional include paths and external library linking

1. Add a project dependency

### Creating a New Module

The Lumberyard Waf build system accepts the following module types, which you can create and add:

****

| Build Module | Description | Project Type |
| --- | --- | --- |
| CryEngineModule | Modules the Lumberyard engine module system loads dynamically while running. For Performance and Release configurations, each project built from one of these is rolled monolithically into the final output. Should the libraries go unlinked, these modules' source is compiled in instead. For Debug and Profile configurations, they instead build as shared libraries. Versioning data is injected on Windows according to the root-folder waf_branch_spec.py file, which is why the waf_files content must carry a Windows resource (`.rc`) file. | Shared Library (Non-Release), Static Library Performance (Performance, Release) |
| CryEngineSharedLibrary | Declares a shared library any other module in Waf may use. Provided they share the dependent project's directory path, such modules attach as a dependency to others via the use keyword. | Shared Library |
| CryEngineStaticLibrary | Declares a static library any other module in Waf may use. Provided they share the dependent project's folder path, such modules attach as a dependency to others via the use keyword. | Static Library |
| CryLauncher | Declares the build definition for launchers, with one created per game project across each supported platform. Whichever launchers the current platform can generate live in the \Code\Launcher subfolder. Bringing in another platform adds a fresh launcher project there built on the CryLauncher module. | Executable |
| CryDedicatedServer | Behaves much like CryLauncher, only it serves dedicated server projects. | Executable |
| CryConsoleApplication | Builds console applications. Under Windows it yields a console application in place of a Windows application. | Executable |
| CryBuildUtility | Declares build utility projects, AZCodeGenerator among them. Such utilities land in a build_utilities group run before the standard build group. | Executable |
| CryFileContainer | Establishes a file container for projects. | None |
| CryEditor | Used by Lumberyard Editor projects. | Executable |
| LumberyardApp |  |  |
| CryEditorUiQt | Used by the CryEditor`UI_QT` plugin. |  |
| CryPlugin | Used by Lumberyard Editor plugin projects. It drops into the \EditorPlugins subfolder on its own and Lumberyard Editor loads it automatically at runtime. | Shared Library |
| CryStandAlonePlugin | Used by Lumberyard Editor plugin projects. Where it differs from CryPlugin: it imports neither SANDBOX nor `EDITOR_COMMON`, enables RTTI, and points nodefaultlib:/ at libcmt. | Shared Library |
| CryPluginModule | Declares shared libraries a Lumberyard Editor plugin can use. When a plugin needs to link to a Cryengine plugin module, it leans on Waf's use feature. | Shared Library |
| CryResourceCompiler | Used by the Resource Compiler, which implicitly names the target rc and places the subfolder at \rc beneath the \configure output folder. | Executable |
| CryResourceCompilerModule | Used by the Resource Compiler, which implicitly names the target rc and places the subfolder at rc beneath the \configure output folder. | Shared Library |
| CryPipelineModule | Declares pipeline modules, such as the ones for the 3ds Max and Maya exporters. | Custom |
| CryQtApplication | Declares Qt 5 applications Lumberyard Editor can start, the Asset Processor for instance. | Executable |
| CryQtConsoleApplication | Declares Qt 5 console applications Lumberyard Editor can start, such as the Asset Processor batch file. | Executable |

The example in this topic walks through creating a CryEngineModule.
