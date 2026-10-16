# Gem Configuration Examples: Gem with an EditorModule and Name

<a id="source-gem-with-an-editormodule-and-name"></a>

In this sample, the gem holds one `EditorModule` and gives the module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "EditorModule",             // Required
            "Name": "Editor"                    // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
 
    bld.DefineGem(
        Editor = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Editor'],
            # file_list = ['mygem_editor.waf_files'],
            # vs_filter = ['Gems'],
            # platforms = ['win', 'darwin'],
            # configurations = ['debug', 'debug_test', 'profile', 'profile_test'],
        ),
    )
```


Prerequisites: [owning section or bus context](gem-with-a-game-module.md).
