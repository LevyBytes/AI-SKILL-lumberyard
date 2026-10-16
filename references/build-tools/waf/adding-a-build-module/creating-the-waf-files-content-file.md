# Adding a Build Module: Creating the .waf_files Content File, Specifying Additional Include Paths and External Library Linking

<a id="source-creating-the-waf_files-content-file"></a> <a id="source-specifying-additional-include-paths-and-external-library-linking"></a>

The example wscript named a file called `myenginemodule.waf_files` as the project content file. That project content file can take any of these forms:
+ One file that declares the project's source files
+ Several files that together declare the project's source files
+ Platform/configuration, where some files apply to just one platform (console-specific files, say)

The `myenginemodule.waf_files` example below shows a simple module made up of six files:

```
{
    "NoUberFile":
    {
        "Root":
        [
            "StdAfx.cpp",
            "StdAfx.h"
        ]
    },
    "myenginemodule_uber_0.cpp":
    {
        "Root":
        [
            "myenginecore.cpp",
            "myenginecore.h",
            "myengineextras.cpp",
            "myengineextras.h"
        ]
    }
}
```

### Specifying Additional Include Paths and External Library Linking

To wire the module up to external modules, update the wscript so it specifies the include path and the related project setting flags for linking, such as includes, lib, libpath, and linkflags.

In this example, you add the following to your module:

1. Google mock libraries for Win x64

1. Preprocessor DEFINE called `USE_GMOCK` to inject into the compile based on the platform Win x64

1. Link-time code generation flag to enable instrumentation (`/LTCG:PGOPTIMIZE`)

Add the following to your wscript module:

```
def build(bld):
 
    bld.CryEngineModule(
        target          = 'MyEngineModule',
        vs_filter       = 'LyEngine',
        file_list       = 'myenginemodule.waf_files',
        pch             = 'StdAfx.cpp',
 
        win_includes    = [bld.Path('Code/SDKs/GoogleMock/include')],
        win_lib         = ['gmock'],
        win_linkflags   = ['/LTCG:PGOPTIMIZE'],
        win_defines     = ['USE_GMOCK'],
        win_x64_debug_libpath       = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Debug')],
        win_x64_profile_libpath     = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_performance_libpath = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_release_libpath     = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')]
    )
```

**Note**
To cover every configuration declared in the `waf_branch_spec`, the following are duplicated: `win_x64_profile_libpath`, `win_x64_profile_performance`, and `win_x64_release_libpath`.


Prerequisites: [owning command, object or section context](creating-a-new-module.md).
