# Modifying Project Settings for Mobile Device Games

<a id="source-modifying-project-settings-for-mobile-device-games"></a> <a id="source-modifying-project-settings-for-mobile-device-games-1"></a> <a id="source-settings-files"></a> <a id="source-using-the-project-settings-tool"></a> <a id="source-image-previews"></a> <a id="source-validation"></a> <a id="source-linked-properties"></a>

The **Project Settings Tool** (PST) lets you make streamlined edits to project settings across every mobile platform at once. It surfaces properties drawn from all of the project settings files, so you can edit and save them together.

**Note**
You need Lumberyard Editor installed, plus an active project that has been created and set as the default, before the **Project Settings Tool** is usable.
For now, platform-specific configuration is limited to Android and iOS.

**Topics**
+ [Settings Files](settings-files.md)
+ [Using the Project Settings Tool](settings-files.md)
+ [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md#mobile-project-settings-tool-properties)

### Settings Files

The settings files that the **Project Settings Tool** edits sit in each project's own directories. The primary one, `[`project.json`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-projects-file.md)`, lives at the root of each project and holds cross-platform settings for platforms such as PC and Android. That same file also carries platform-specific settings for PC and Android.

The iOS project settings are found in `project_name\Root\Gem\Resources\PlatformLauncher\Info.plist`. Plist files use a particular flavor of XML that stores properties as dictionaries. Every plist file shares a handful of properties common across platforms, even though each file keeps its own copy.

To read more about `.plist` files, see [About Info.plist Keys and Values] and [Core Foundation Keys].

For iOS-specific settings, see [iOS Keys].

### Using the Project Settings Tool

The **Project Settings Tool** is where you adjust settings tied to the current project.

**To open the PST**

1. From Lumberyard Editor, choose **File**, **Project Settings**, **Project Settings Tool**.

1. Within the **Project Settings Tool**, look over and adjust your settings. Pausing on any property surfaces a tooltip with more detail; you can also consult [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md#mobile-project-settings-tool-properties).
   + The **Base Settings** apply to all platforms.
   + The **Platform Settings** section has tabs for platform-specific settings.

1. To roll the settings back to what's currently on disk (in your settings files) before saving, choose **Reload**.

Illustration: The Project Settings Tool interface with Base Settings and Platform Settings. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

### Image Previews

When a setting takes an image — **Icons** and **Splashscreens**, for instance — the **Project Settings Tool** renders a preview using the image destined for each dpi or size.

Illustration: The Project Settings Tool displays image previews for image settings, such as for Splashscreens and Icons. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

### Validation

As you type values into the **Project Settings Tool**, it checks them and flags any that don't fit the chosen setting.

An invalid value is marked by a red outline around the setting. Pausing on the setting also brings up the error message explaining why the field is invalid.

Illustration: The Project Settings Tool displays a red outline and an error message for incompatible inputs on settings. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

### Linked Properties

Properties that resemble one another can be linked together. Once linked, editing any one of them pushes the same change out to every other property in the link.

**To work with link properties**

1. In the **Project Settings Tool**, go to the property you'd like to link. Linkable properties carry a chain-link icon.

1. Hover over the link icon to see which properties are tied together. Linkable properties get linked automatically on load from the settings file whenever all the relevant properties already share a value.

1. Any link can be turned on or off. Clicking the icon enables a link, and every property it links to picks up the current value.

When a property's link is on and pointed at a valid property, the link icon shows intact with an orange outline.
Illustration: The Bundle Identifier property is linked to the Android Package Name. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

When a property's link is broken or off, the link icon shows broken and loses its orange outline.
Illustration: The Package Name property is linked to the iOS Bundle Identifier. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

1. Clicking the icon a second time disables the link.

**Note**
A few properties stay linked permanently and can't be disabled — for example **Base Settings - Project Name** and **iOS - Bundle Name**. This keeps properties that must match across platforms accurate. Should the **Project Settings Tool** find the always-linked properties disagreeing between settings files, the `project.json` values win.
