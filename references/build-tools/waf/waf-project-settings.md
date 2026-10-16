# Waf Project Settings: Waf Project Settings, Platform and Configuration Targeting, Features

<a id="source-waf-project-settings"></a> <a id="source-waf-project-settings-1"></a> <a id="source-platform-and-configuration-targeting"></a> <a id="source-features"></a>

As you set up a project's build settings (wscript), the build modules accept a number of distinct project settings that let you dial in the right parameters for the project.

Valid attributes for the various build modules appear in the table that follows.

**Build attributes**

| Attribute | Description | Target to Platform or Configuration |
| --- | --- | --- |
| additional_manifests | Extra manifests to attach to MSVC applications | Y |
| additional_settings | A container that bundles compile settings and applies them recursively; handy when you need per-file options inside a project. You could, for instance, switch off precompiled headers on one file like this:  ... additional_settings = Settings ( files = 'my_file.cpp', disable_pch=True ) | Y |
| build_in_dedicated | Defaults to True; set to False and the module is skipped when building under dedicated server mode | N |
| cflags | Extra C flags handed to the compiler | Y |
| cxxflags | Extra CXX flags handed to the compiler | Y |
| defines | Further pre-processor defines for the project, as a list | Y |
| enable_rtti | Turns RTTI on for a given module | Y |
| export_defines | Definitions, as a list, added to whichever module holds a 'use' dependency on this one | Y |
| export_definitions | Export definitions, as a list, exported by way of the /DEF: compiler option | Y |
| export_includes | Extra include paths, as a list, added to whichever module holds a 'use' dependency on this one | Y |
| features | Further custom features layered onto the project as it builds | Y |
| file_list | A list of file specs naming the files the project pulls in | Y |
| files | The files the module pulls in, as a list | N |
| force_dynamic_crt | Compels the project to use the dynamic runtime CRT | N |
| force_static_crt | Compels the project to use the static runtime CRT | N |
| framework | (Darwin) Names the framework to use | Y |
| frameworkpath | (Darwin) Extra paths to scan for frameworks | Y |
| includes | Extra include paths for the module | Y |
| lib | Extra input libraries to link against | Y |
| libpath | Extra library paths for the module | Y |
| linkflags | Extra linker flags handed to the linker | Y |
| meta_includes | Extra meta includes for WinRT, supplied through the /AI compiler option | Y |
| need_deploy | A hint to deploy the module ahead of debugging it in Visual Studio | N |
| output_sub_folder | An optional subfolder beneath the target output folder into which the module binary is copied | N |
| pch | Names the precompiled header (PCH) file when one is in use | N |
| platforms | The platforms the module is allowed to build on, as a list; leave it out and no specific platform is targeted at the project-definition level | N |
| priority_includes | Behaves like the includes paths, but this include list goes ahead of those set in the includes paths | N |
| source | Source files added straight to the project, as a list | N |
| target | The target's project name | N |
| use | A list of static-library modules within the Waf build that you can hang dependencies and static links onto | Y |
| uselib | Names a 3rd party library to add as a dependency | Y |
| vs_filter | The folder filter in the generated solution file under which this project sits | N |

### Platform and Configuration Targeting

Where it is permitted (check the third column in the table above), an attribute value can be made to apply only under specific target platforms and configurations. Any attribute can either hold for all builds or be narrowed to a particular platform/configuration pairing:
+ **[Attribute]** – Holds for the attribute across any target platform/configuration
+ **[target_platform]_[attribute]** – Holds for the attribute under any configuration on one specific target platform
+ **[configuration]_[attribute]** – Holds for the attribute under one specific configuration on any target platform
+ **[target_platform]_[configuration]_[attribute]** – Holds for the attribute on one specific target platform paired with one specific configuration

### Features

Custom features are something the Lumberyard Waf system lets you use to extend a project's build pipeline with extra functionality.

**Build features**

| Feature | Description |
| --- | --- |
| qt5 | Runs files through the QT5 moc processor |
| generate_rc_file | Produces an RC file and copies in resources like the icon file; win_x64 only |
| wwise | Wires up the environment, includes, libraries, and library paths so the build compiles and links with Wwise |
| GoogleMock | Wires up the environment, includes, libraries, and library paths so the build compiles and links with Google Mock |
| AWSNativeSDK | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the AWS Native SDK library |
| AWSGameLift | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the AWS GameLift library |
| GridMate | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the GridMate library |
