# Gem Structure: Gem Structure, Gem Assets, Gem Icon File, Gem JSON File

<a id="source-gem-structure"></a> <a id="source-gem-structure-1"></a> <a id="source-gem-assets"></a> <a id="source-gem-icon-file"></a> <a id="source-gem-json-file"></a>

Any given gem package may hold the following:
+ Assets
+ A `gem.json` file
+ An icon file
+ Code

**To locate Lumberyard Gems**
+ Head to the `lumberyard_version\dev\Gems` directory. See [Gems Available in Lumberyard](../gems-available-in-lumberyard.md) for more.

**Topics**
+ [Gem Assets](gem-assets.md)
+ [Gem Icon File](gem-assets.md)
+ [Gem JSON File](gem-assets.md)
+ [Gem Code](module-types.md)
+ [Gem List File – gems.json](wscript-and-modules.md)
+ [Accessing Gems in Code](wscript-and-modules.md)
+ [Gem Configuration Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gem-configuration-examples.md)

### Gem Assets

Every gem keeps an `Assets` directory holding its models, textures, scripts, and animations. You reach those asset files exactly the way you would in a game project, with Lumberyard treating this root directory as the base for locating asset paths. When it goes looking for `textures\rain\rainfall_ddn.tif`, for instance, it searches the `<GemName>\Assets\textures\rain\rainfall_ddn.tif` directory.

### Gem Icon File

A gem's icon is a `.jpg`, `.png`, or `.gif` file. The example below shows the icon belonging to the [Lightning Arc Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-lightning-arc.md).

Illustration: Icon file for the Lightning Arc gem. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-structure.md)).

### Gem JSON File

**Example**
The example file here holds the gem's metadata along with the properties that follow.

```
{
    "GemFormatVersion": 4,                                 // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6",            // Required
    "Name": "ExampleGem",                                  // Required
    "DisplayName": "Environment Gem",                      // Optional, defaults to the [Name] field
    "Summary": "Gem description.",                         // Optional, defaults to ""
    "Tags": [                                              // Optional, defaults to []
        "Weather",
        "Weather Effects",
        "Sky"
    ],
    "EditorTargets": ["RainEditorPlugin"],                // Optional, defaults to [ ]
    "LumberyardVersion": ["==1.11.0.0"],                  // Optional
    "Version": "1.0.0",                                   // Required
    "IconPath": "path\preview.png",                       // Optional, defaults to ""
    "Modules": [                                          // Optional
        {
            "Type": "ModuleType",                         // Required
            "Name": "ModuleName",                         // Required
            "Extends": "GameModule"                       // Optional
        }                        
            
    ],                                                      
    "Dependencies": [                                     // Optional, defaults to []
        {                                    
            "Uuid": "d378b5a7b47747d0a7aa741945df58f3",   // Required
            "VersionConstraints": ["~>1.0"],              // Required, must not be empty
            "_comment": "other_gem_name"                  // Optional, useful comment
        }
    ]
}
```
