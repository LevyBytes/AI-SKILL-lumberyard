# Adding a Build Module: Adding and Linking to a Project Dependency

<a id="source-adding-and-linking-to-a-project-dependency"></a>

When you want to link against another module built inside the system, the build's `use` parameter handles it.

Update your wscript module to link to the CryPerforce module:

```
def build(bld):
 
    bld.CryEngineModule(
        target          = 'MyEngineModule',
        vs_filter       = 'LyEngine',
        file_list       = 'myenginemodule.waf_files',
        pch             = 'StdAfx.cpp',
        use             = ['CryPerforce'],
 
        win_includes    = [bld.Path('Code/SDKs/GoogleMock/include')],
        win_lib         = ['gmock'],
        win_defines     = ['USE_GMOCK'],
        win_x64_debug_libpath       = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Debug')],
        win_x64_profile_libpath     = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_performance_libpath = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_release_libpath     = [bld.Path('Code/SDKs/GoogleMock/bin/x64/Release')]
    )
```


Prerequisites: [owning command, object or section context](creating-a-new-module.md).
