# Configuring the Asset Pipeline

<a id="source-configuring-the-asset-pipeline-using-resource-compiler-best-practices-for-working-with-skinned-meshes-for-animation-add-cloth-colliders-to-actors"></a> <a id="source-overview"></a> <a id="source-configuring-the-asset-pipeline"></a> <a id="source-configuring-the-asset-pipeline-1"></a> <a id="source-platforms-section"></a> <a id="source-platform-definition-subsection"></a>

**Important**
For adding asset types to the pipeline, the Asset Builder SDK is now favored over the legacy `rc.exe` program. Rather than using `rc.exe`, build a builder module that you derive from the `BuilderSDK`; these modules configure themselves. For how-to guidance and examples on writing builders that handle your own asset types, see [Creating a Custom Asset Builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md). Steering away from the old `rc.exe` pipeline is recommended, though it remains available should you have legacy code.

You configure the Lumberyard asset pipeline by editing the `\dev\AssetProcessorPlatformConfig.ini` file that the `rc.exe` program reads. Adding your own asset types is a matter of changing the file's sections that this document covers. Once you check your config-file changes in, the asset versions on your collaborators' machines update on their own — so there's no need to refresh the cache by hand on each coworker's computer.

There are six sections in `AssetProcessorPlatformConfig.ini`. The `.ini` file follows the standard Qt/Windows `.ini` formatting rules: a semicolon marks the start of a comment, and square brackets enclose named sections.

**Important**
Inside `.ini` files, backslashes carry special meaning. To write a literal backslash, you have to precede it with a second backslash. The asset processor and asset pipeline sidestep file-path trouble by using forward slashes for path names. Even so, any backslashes you put inside regular expressions need escaping as well so the regex system reads them correctly. For instance, you'd write the regular expression `.*\/Levels\/.*` like this:

```
.*\\/Levels\\/.*
```

Alongside the `AssetProcessorPlatformConfig.ini` file (which lives in the `/lumberyard_version/dev` directory), you can also bring in the following:
+ `AssetProcessorGamePlatformConfig.ini` – Drop this file in your game project folder to override any project-specific configurations. The end configuration is what you get from merging both files, and because the `AssetProcessorGamePlatformConfig.ini` file is read last, it wins.
+ `AssetProcessorGemConfig.ini` – Place this file in the gem folder so an enabled gem can shape the asset processor configuration. The effect resembles editing the root file, only without leaving permanent marks on it. As an example, you could add an `AssetProcessorGemConfig.ini` file for the Cloud gem to the `/lumberyard_version/dev/Gems/Clouds` directory.

You arrive at the final configuration by merging the following files in this order:
  + `dev/AssetProcessorPlatformConfig.ini`
  + `dev/Gems/GEM_NAME1/AssetProcessorGemConfig.ini`
  + `dev/Gems/GEM_NAME2/AssetProcessorGemConfig.ini`
  + `dev/Gems/GEM_NAME3/AssetProcessorGemConfig.ini`
  + `your_project_folder/AssetProcessorGamePlatformConfig.ini`

### Platforms Section

Two subsections sit inside the `Platforms` section:
+ `Platform Definition` – Defines which platforms exist when you use the `[Platform platformName]` section header.
+ `Platforms` – Defines which of the platforms are enabled by default in your project.

### Platform Definition Subsection

The subsections below are where you define an operating system together with its attributes. The operating system's name goes in the section header — `pc` or `ios`, for example.

```
[Platform pc]
tags=tools,renderer
```

```
[Platform ios]
tags=mobile,renderer
```

You're able to define the `tags` attribute and pin tags onto an operating system, which lets you drive behavior off those tags. For instance, you could opt to compile textures on every operating system carrying the mobile tag rather than calling out operating systems one by one. Were you to bring more mobile operating systems into your configuration, the mobile tag would fold them in whenever you adjust behavior — sparing you from recompiling and reworking every rule and builder to account for the new operating systems.
