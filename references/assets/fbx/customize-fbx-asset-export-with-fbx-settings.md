# Customize FBX asset export with FBX Settings: Customize FBX asset export with FBX Settings, FBX Settings introduction

<a id="source-customize-fbx-asset-export-with-fbx-settings"></a> <a id="source-customize-fbx-asset-export-with-fbx-settings-1"></a> <a id="source-fbx-settings-introduction"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

Anything you create in third-party content tools — meshes, actors, PhysX colliders, motions — has to be exported into a runtime format for your project. To get assets into Lumberyard, export them from your content application as `.fbx` files, then drop those `.fbx` files into one of your project's asset directories. The reason Lumberyard treats `.fbx` as its intermediate format is that nearly every modeling and animation application can read and write `.fbx` files.

**Topics**
+ [FBX Settings introduction](customize-fbx-asset-export-with-fbx-settings.md)
+ [FBX Settings export properties](fbx-settings-export-properties.md)
+ [FBX Settings mesh export](fbx-settings-mesh-export.md)
+ [FBX Settings actor export](fbx-settings-actor-export.md)
+ [FBX Settings motion export](fbx-settings-motion-export.md)
+ [FBX Settings PhysX export](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/fbx-physx-export.md)
+ [Multiple UV sets for meshes and actors](multiple-uv-sets-for-meshes-and-actors.md)
+ [FBX soft naming conventions](fbx-soft-naming-conventions/viewing-soft-naming-conventions.md)

### FBX Settings introduction

As soon as you place `.fbx` files into a project asset directory, **Asset Processor** spots the new or changed files, works out what they hold, and exports the data using basic settings. That said, `.fbx` files can be intricate, sometimes carrying data an artist, animator, or designer needs but a runtime asset does not. Some data in a `.fbx` file calls for special treatment — higher-precision vertex data or a switch in coordinate space, for instance. **FBX Settings** lets you choose which data from the `.fbx` file gets exported and how **Asset Processor** should handle it.

Customizing export properties and adding modifiers in **FBX Settings** produces a matching `.assetinfo` file holding those settings for the `.fbx` file, while the `.fbx` file itself stays untouched. When **Asset Processor** exports the `.fbx` file, it draws on the settings stored in the `.assetinfo` file to build the runtime asset.

Sample `.fbx` files live in the `lumberyard_version\dev\SamplesProject\Objects\Tutorials\Fbx` directory; you can also type **fbx** into the search field at the top of **Asset Browser** to surface the `.fbx` files in your current project.
