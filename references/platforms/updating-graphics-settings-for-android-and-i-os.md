# Updating Graphics Settings for Android and iOS

<a id="source-updating-graphics-settings-for-android-and-ios"></a> <a id="source-updating-graphics-settings-for-android-and-ios-1"></a> <a id="source-updating-graphics-performance-in-lumberyard-editor"></a> <a id="source-modifying-graphics-configuration-files"></a>

For mobile hardware, Lumberyard offers low, medium, high, and very high graphics performance tiers. Within Lumberyard Editor you can switch the graphics settings to mimic Android and iOS devices. That makes it easy to visually verify your mobile games inside Lumberyard Editor as you develop.

### Updating Graphics Performance in Lumberyard Editor

Pick a graphics setting for Android or iOS through Lumberyard Editor's **Graphics Performance** menu.

**To update graphic settings in Lumberyard Editor**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Performance**.

1. Choose **Android** or **iOS**, then pick a setting. For more, see [Editor Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md#lumberyard-editor-menus-config-spec).

Illustration: Lumberyard Editor Graphics Performance menu for Android ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)).

Selecting a graphics performance setting updates the `r_GraphicsQuality` console variable on its own with a matching value:
+ Very High: `4`
+ High: `3`
+ Medium: `2`
+ Low: `1`

You can adjust the `r_GraphicsQuality` console variable's default in each OS configuration file. Those files live in the `lumberyard_version\dev\Cache\game_project\pc` directory.

**Example iOS Configuration File**
Below is a sample `system_ios_ios.cfg` file.

Illustration: Example of the system_ios_ios.cfg configuration file ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)).

With `r_GraphicsQuality` set to **0**, the graphics performance tier is chosen automatically from the device model or total RAM. The mapping between mobile device models and graphics performance tiers lives in the `android_models.xml` and `ios_models.xml` files, in the `lumberyard_version\dev\Cache\game_project\pc\game_project\config` directory.

**Example**
Below is a sample `ios_models.xml` file.

Illustration: Example of the ios_models.xml file ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)).

### Modifying Graphics Configuration Files

The **Graphics Settings** window in Lumberyard Editor lets you edit the graphics settings for each OS configuration file. You can likewise edit the configuration files across the low, medium, high, and very high graphics tiers.

**To modify a graphics configuration file**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Settings**.

1. In the **Graphics Settings** window, for **Platform**, choose **Android** or **iOS** for the configuration file you intend to edit.
Illustration: Platform drop-down list in the Graphics Settings window. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)).

1. Adjust each parameter's graphics setting as needed.
Illustration: Parameters for the iOS configuration file in the Graphics Settings window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)).

1. Click **Save**.
**Note**
The configuration file is written to the `lumberyard_version\dev\game_project\Config` directory. Asset Processor ranks this configuration file's settings ahead of the engine's default configuration file, which sits in the `lumberyard_version\dev\Engine\Config` directory.
