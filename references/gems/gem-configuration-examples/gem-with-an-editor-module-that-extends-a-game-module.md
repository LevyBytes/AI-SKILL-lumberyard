# Gem Configuration Examples: Gem with an EditorModule that Extends a GameModule

<a id="source-gem-with-an-editormodule-that-extends-a-gamemodule"></a>

In this sample, the gem holds two module types, `GameModule` and `EditorModule`, names both, and has the `EditorModule` extend the other.

```
{
    "GemFormatVersion": 4,                      // Required  
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule",               // Required
            "Name": "Components"                // Optional
        },
        {
            "Type": "EditorModule",            // Required
            "Name": "Editor",                  // Required
            "Extends": "Components"            // Optional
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
            defines     = ['MY_GEM'],
            use         = ['AzCore'],
        ),
        Editor = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Editor'],
            # file_list = ['mygem_components.waf_files', 'mygem_editor.waf_files'],
            # vs_filter = ['Gems'],
            # platforms = ['win', 'darwin'],
            # configurations = ['debug', 'debug_test', 'profile', 'profile_test'],
            # defines   = ['MY_GEM'], # this is inherited from Components
            use         = ['AzToolsFramework'], # This overrides the Components module's 'use', so only 'AzToolsFramework' is 'use'd
        ),
    )
```


Prerequisites: [owning section or bus context](gem-with-a-game-module.md).
