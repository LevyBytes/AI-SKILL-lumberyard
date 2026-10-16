# Waf User Options and Settings: Windows

<a id="source-windows"></a>

For Visual Studio, the settings below come from the `lumberyard_version\dev\_WAF_\settings\platforms\common.win_msvc.json` file.

**Visual Studio Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs_solution_automatically | --generate-vs-solution-automatically | Produces Visual Studio solutions on its own at every configure. | True |

The Visual Studio 2017 settings below are read from the `lumberyard_version\dev\_WAF_\settings\platforms\platform.win_x64_vs2017.json` file.

**Visual Studio 2017 Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs2017_projects_automatically | --generate-vs2017-projects-automatically | When the Windows VS2017 platform is on, produces Visual Studio 2017 projects and solutions by itself at every configure. | True |
| vs2017_solution_name | --vs2017-solution-name | What the generated Visual Studio 2017 solution is called. | LumberyardSDK_vs2017 |
| win_vs2017_vcvarsall_args | --win-vs2017-vcvarsall-args | Extra arguments handed to the vcvarsall.bat file. |  |
| win_vs2017_vswhere_args | --win-vs2017-vswhere-args | The arguments handed to vswhere while it finds Visual Studio 2017 executables. By default the ceiling stops just short of Visual Studio's next major release, and the floor is the most recent known ABI break for Lumberyard builds. | -version [15.9.28307.770,16.0) |
| win_vs2017_winkit | --win-vs2017-winkit | Which windows kit Visual Studio 2017 targets when building for Windows. |  |

For Visual Studio 2019, the settings below are read from the `lumberyard_version\dev\_WAF_\settings\platforms\platform.win_x64_vs2019.json` file.

**Visual Studio 2019 Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs2019_projects_automatically | --generate-vs2019-projects-automatically | When the Windows VS2019 platform is on, produces Visual Studio 2019 projects and solutions by itself at every configure. | True |
| vs2019_solution_name | --vs2019-solution-name | What the generated Visual Studio 2019 solution is called. | LumberyardSDK_vs2019 |
| win_vs2019_vcvarsall_args | --win-vs2019-vcvarsall-args | Extra arguments handed to the vcvarsall.bat file. |  |
| win_vs2019_vswhere_args | --win-vs2019-vswhere-args | The arguments handed to vswhere while it finds Visual Studio 2019 executables. By default the ceiling stops just short of Visual Studio's next major release, and the floor is the most recent known ABI break for Lumberyard builds. | -version [16.2.29230.47,17.0) |
| win_vs2019_winkit | --win-vs2019-winkit | Which windows kit Visual Studio 2019 targets when building for Windows. |  |


Prerequisites: [owning Waf User Options and Settings context](default-settings-json.md).
