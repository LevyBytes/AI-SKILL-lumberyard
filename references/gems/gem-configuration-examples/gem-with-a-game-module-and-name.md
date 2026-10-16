# Gem Configuration Examples: Gem with a GameModule and Name, Gem with a StaticLib and Name

<a id="source-gem-with-a-gamemodule-and-name"></a> <a id="source-gem-with-a-staticlib-and-name"></a>

In this sample, the gem holds one `GameModule` and gives that module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule",               // Required
            "Name": "Components"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
 
    bld.DefineGem(
        Components = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Components'],
            # file_list = ['mygem_components.waf_files'],
            # vs_filter = ['Gems'],
        ),
    )
```

### Gem with a StaticLib and Name

In this sample, the gem holds one `StaticLib` module and gives that module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "StaticLib",                // Required
            "Name": "HelperCode"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
 
    bld.DefineGem(
        HelperCode = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.HelperCode'],
            # file_list = ['mygem_helpercode.waf_files'],
            # vs_filter = ['Gems'],
        ),
    )
```


Prerequisites: [owning section or bus context](gem-with-a-game-module.md).
