# Adding a Build Module: Build Module Keywords, Creating a Basic Wscript Module

<a id="source-build-module-keywords"></a> <a id="source-creating-a-basic-wscript-module"></a>

What follows are the general keywords the build modules accept. The targetable keywords listed can be narrowed to a particular platform or configuration. On its own a keyword applies across every supported platform and configuration, but to make a keyword platform- or configuration-specific you must embed the platform or configuration name within it.

A few more things to keep in mind:
+ For values that combine platform and configuration, the general form is *&lt;platform&gt;_&lt;configuration&gt;_&lt;keyword&gt;*.
+ For platform-specific values, the general form is *&lt;platform&gt;_&lt;keyword&gt;*
+ For configuration-specific values, the general form is *&lt;configuration&gt;_&lt;keyword&gt;*

To cut down on repetition in `wscript` files, you can use the following keyword macros:

***&lt;platform&gt;*_ndebug_*&lt;keyword&gt;***
This macro spares you from repeatedly listing certain non-debug flags. Lumberyard has a single debug configuration and three non-debug ones.

****

| Keyword | Description | Targetable? |
| --- | --- | --- |
| target | The target project's name. |  |
| platforms | Which platforms this module is limited to. Leave it out and it defaults to all, meaning every supported target platform on the current host. | No |
| configurations | Which configurations this module is limited to. Leave it out and it defaults to all. Beyond the usual configurations (debug, profile, and release), a configuration can be tied to one platform by prefixing the configuration with the platform name and a colon. So a module supporting only debug and profile on iOS would list `ios:debug` and `ios:profile`. |  |
| file_list | The .waf_files JSON file holding the project's file list definition. | Yes |
| pch | The precompiled header's name. Supplying it switches precompiled headers on. |  |
| use | Extra projects to bring in as a use dependency. | Yes |
| uselib | Extra libraries to draw on. | Yes |
| defines | Extra preprocessor defines for the project. | Yes |
| includes | Extra include paths. | Yes |
| cflags | Extra C flags. | Yes |
| cxxflags | Extra C++ flags. | Yes |
| lib | Extra libraries to link against. | Yes |
| libpath | An extra library include path. | Yes |
| stlib | A boolean that marks the module as a static library. | Yes |
| stlibpath | The lib path for static libs (usually identical to any lib). | Yes |
| linkflags | Extra link flags applied during the linker phase. | Yes |
| export_definitions | The export definition filename (.def file). | Yes |
| features | Any extra features to tag onto this project. | Yes |
| output_file_name | An output file name that overrides the target-based default output file. | Yes |
| framework | Extra frameworks (Darwin). | No |
| frameworkpath | Extra framework paths (darwin). | No |
| export_defines | Extra preprocessor defines passed along to any module that takes the current module as a project dependency. | No |
| export_includes | Extra library include paths passed along to any module that takes the current module as a project dependency. | No |
| additional_settings | Extra settings applied to specific files. | Yes |
| meta_includes | Meta includes for WinRT. | Yes |
| files | An alternate route for passing files into a build project for processing. | Yes |
| winres_includes | Extra include paths for the winres compiler. | No |
| winres_defines | Extra defines for the winres compiler. | No |
| enable_rtti | A flag that turns on rtti settings for a project. | Yes |
| rpath | Extra relative library paths (Darwin). | No |

### Creating a Basic Wscript Module

In the wscript file you declare the module name (`target`), the `.waf_files` content file (`file_list`), the Visual Studio filter (`vs_filter`), and the precompiled headers (`pch`).

Create a wscript module with the following:

```
def build(bld):
 
    bld.CryEngineModule(
        target      = 'MyEngineModule',
        vs_filter   = 'LyEngine',
        file_list   = 'myenginemodule.waf_files',
        pch         = 'StdAfx.cpp'
    )
```

For the Lumberyard Waf build system to discover the new folder and script, that folder has to be added to the list of subfolders that get recursed. Because this project goes under `lumberyard_version/Code/CryEngine/MyEngineModule`, the wscript in the parent `lumberyard_version/Code/CryEngine` folder needs updating.

Update the wscript located in the `lumberyard_version/Code/CryEngine` folder with the following:

```
SUBFOLDERS = [
        'CryInput',
        'Cry3DEngine',
        ...
        'MyEngineModule',
    ]
 
def build(bld):
    # Recursive into all sub projects
    bld.recurse(SUBFOLDERS)
```


Prerequisites: [owning command, object or section context](creating-a-new-module.md).
