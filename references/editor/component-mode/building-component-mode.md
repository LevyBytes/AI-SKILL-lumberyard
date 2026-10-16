# Step 6: Building Component Mode: Step 6: Building Component Mode

<a id="source-step-6-building-component-mode"></a> <a id="source-step-6-building-component-mode-1"></a>

The procedure below has you build the editor, which is what lets your changes show up inside Lumberyard Editor.

**To build Component Mode**

1. Navigate to the `lumberyard_version\dev\Gems\LmbrCentral\Code` directory.

1. In a text editor, open the `lmbrcentral_editor.waf_files.waf` file.

1. Locate the `"Source/Rendering":` section and drop in the files you authored for a Component Mode.
**Example**

```
   "Source/Rendering/EditorPointLightComponent.h",
   "Source/Rendering/EditorPointLightComponent.cpp",
   "Source/Rendering/EditorPointLightComponentMode.h",
   "Source/Rendering/EditorPointLightComponentMode.cpp",
```

1. Save the file.

1. Navigate to the `lumberyard_version/dev` directory.

1. From a command-line window, type the commands below to build the editor.

```
   lmbr_waf configure
```

```
   lmbr_waf build_win_x64_vs2017_profile -p all
```

1. Once the build finishes successfully, launch Lumberyard Editor and either open or make a level.

1. Within the viewport, spawn an entity, give it the **Point Light** component, and then do one of these:
   + Double-click the entity
   + In the **Entity Inspector**, choose **Edit**
`Illustration: Component Mode appears in the Entity Inspector in Lumberyard. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/building-component-mode.md)).(programmers-guide-component-mode-2.png)`

1. Edit your component directly in the viewport. Grabbing the manipulator on the **Point Light** component lets you resize the lit area's radius.

1. Once you're finished, choose **Done**.
