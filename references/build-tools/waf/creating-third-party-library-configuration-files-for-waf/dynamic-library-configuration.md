# Creating Third\-Party Library Configuration Files for Waf: Abstraction - {, Supported Library Types, Header-only Libraries

<a id="source-supported-library-types"></a> <a id="source-header-only-libraries"></a>

```
{
    "name": "DYNAMIC_LIB_B",
    "source": "3rdParty",
    "description": "My Dynamic Library B",
    "includes": "includes",
    "platform": {
        "win_x64_vs2017": {
            "importlibpath": [
                "win32/lib"
            ],
            "import": [
                "dynamiclibb.lib"
            ],
            "shared": [
                "dynamiclibb.dll"
            ]
        },
        "darwin_x64": {
            "importlibpath": [
                "osx/lib"
            ],
            "import": [
                "libdynamiclibb.a"
            ],
            "shared": [
                "libdynamiclibb.dylib"
            ]
        }
    }
}
```

With those in place, `ProjectOne`'s `wscript` declaration shrinks to this:

**Example**
**`ProjectOne\wscript`**

```
def build(bld):
    bld.LumberyardSharedLibrary(
        target = 'ProjectOne',
        ...
        uselib = ['STATIC_LIB_A', 'DYNAMIC_LIB_B'],
        ...
    )
```

Once these third-party configuration files exist, the same simplification carries over to any project or module across Lumberyard.

### Supported Library Types

These library types are supported by third-party configuration files:
+ [Header Only](dynamic-library-configuration.md#source-header-only-libraries)
+ [Static](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md#waf-third-party-library-configurations-static-libraries)
+ [Shared/Dynamic](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-third-party-library-configurations.md#waf-third-party-library-configurations-shared-libraries)

**Note**
To keep things simple, the remainder of this topic calls shared/dynamic libraries just 'shared'.

### Header-only Libraries

For a dependent project or module, a header-only library supplies just its include paths and nothing else. The third-party library configuration file in the example below holds a header-only library definition:

**Example**
**`rapidxml.json`**

```
{
    "name": "rapidxml",
    "source": "@3P:rapidxml@",
    "description": "Rapid XML header only library",
    "header_only": "True",
    "includes": [
        "include"
    ],
    "defines": [],
    "lib_required": "False"
}
```

All this short declaration names is the `includes` header path, a subdirectory under the `source` directory. That `source` directory comes from the alias pattern `@3P:`*XXX*`@`. The remaining attributes in this file are described under [Third-Party Library Configuration File Attributes](third-party-library-configuration-file-attributes.md).


Prerequisites: [owning command, object or section context](key-features.md), [full section setup and conditions](abstraction.md).
