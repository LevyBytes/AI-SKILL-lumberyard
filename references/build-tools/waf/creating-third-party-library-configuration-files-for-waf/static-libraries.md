# Creating Third\-Party Library Configuration Files for Waf: Static Libraries, Platform-Specific Information

<a id="source-static-libraries"></a> <a id="source-platform-specific-information"></a>

Configuration files for static third-party libraries spell out header include paths, library include paths, and library names so a dependent project or module can pull them in. The third-party library configuration file in the next example carries a declaration for a simple static library.

**Example**
**`lz4.json`**

```
{
    "name": "lz4",
    "source": "@3P:lz4@",
    "description": "LZ4 Compression Library",
    "includes": [
        "lib"
    ],
    "defines": [],
    "lib_required": "True",
    "shared_required": "False",
    "platform": {
        "win_x64_vs2017": {
            "libpath_debug": [
                "build/win_x64/vc140/debug"
            ],
            "libpath_release": [
                "build/win_x64/vc140/release"
            ],
            "lib": [
                "lz4.lib"
            ]
        },
        "win_x64_vs2019": "@win_x64_vs2017", 
        ...
```

#### Platform-Specific Information

On top of the attributes covered for a header-only definition, the example above adds platform-specific values. The `platform` attribute holds a dictionary of target platform sections, and every target platform has to be named here. A target platform that isn't listed simply won't have this third-party library definition applied when it builds. For each platform, static libraries have to give the library path (`libpath`) and the library file names (`lib`) to link against. The `libpath` configuration extension used in the example above is covered later in this topic.


Prerequisites: [owning command, object or section context](key-features.md).
