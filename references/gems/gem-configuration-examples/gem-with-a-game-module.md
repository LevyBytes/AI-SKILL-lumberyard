# Gem Configuration Examples

<a id="source-gem-configuration-examples-landscape-canvas-gem-programming-with-gems-cryentity-removal-gem-"></a> <a id="source-overview"></a> <a id="source-gem-configuration-examples"></a> <a id="source-gem-configuration-examples-1"></a> <a id="source-gem-with-a-gamemodule"></a>

Below are sample configurations for gems together with their `wscript` files.

**Contents**
+ [Gem with a GameModule](gem-with-a-game-module.md)
+ [Gem with a GameModule and Name](gem-with-a-game-module-and-name.md)
+ [Gem with a StaticLib and Name](gem-with-a-game-module-and-name.md)
+ [Gem with an EditorModule and Name](gem-with-an-editor-module-and-name.md)
+ [Gem with an EditorModule that Extends a GameModule](gem-with-an-editor-module-that-extends-a-game-module.md)
+ [Gem with a StaticLib and Standalone Module](gem-with-a-static-lib-and-standalone-module.md)
+ [Gem with a Header Only Library with Unit Testing](gem-with-a-header-only-library-with-unit-testing.md)
+ [Gem with a StaticLib Only and Unit Testing](gem-with-a-static-lib-only-and-unit-testing.md)

### Gem with a GameModule

In this sample, the gem registers a single module of type `GameModule`.

```
{
    "GemFormatVersion": 4,
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
 
    bld.DefineGem(
        # The following are the default settings, and do not need to be specified (unless changes are preferred)
        # target    = ['MyGem'],
        # file_list = ['mygem.waf_files'],
        # vs_filter = ['Gems'],
    )
```
