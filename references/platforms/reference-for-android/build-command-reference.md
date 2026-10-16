# Reference for Android: Reference for Android, Build command reference, Commands, Build variants

<a id="source-reference-for-android"></a> <a id="source-reference-for-android-1"></a> <a id="source-build-command-reference"></a> <a id="source-commands"></a> <a id="source-build-variants"></a>

This section is a reference for the commands and build settings Lumberyard uses when working with the Android platform. For general information and system-wide build settings or commands, see the following topics.
+ [Waf Commands and Options](../../build-tools/waf/waf-commands-and-options/waf-configuration.md)
+ [Waf Project Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-project-settings.md)

**Topics**
+ [Build command reference](build-command-reference.md)
+ [Waf settings](waf-settings.md)
+ [Android build configuration file](waf-settings.md)
+ [Other command-line arguments](other-command-line-arguments.md)
+ [Lumberyard project settings for Android](lumberyard-project-settings-for-android.md)

### Build command reference

This part covers the build variants and commands `lmbr_waf` uses to build and deploy Android projects. The `lmbr_waf` commands take the shape `command_android_armv8_clang_variant`. To deploy a debug build to a device, for example, run the following command:

```
lmbr_waf deploy_android_armv8_clang_debug -p game_and_engine
```

**Tip**
 Because you never have to build the editor or any tools for Android, the `game_and_engine` project spec is always a safe pick for any Android command.

Every legal value for the various pieces of a command is indexed here. You can also list all available Android build commands by running `lmbr_waf --help` from the command line.

### Commands

**build**
Compiles whichever Lumberyard project is currently selected.

**deploy**
Pushes a build to a connected device by hand.

**clean**
Wipes out local build artifacts. This command performs no cleanup on the device.

**package**
Rolls your project's contents into one distributable APK.

### Build variants

**debug**
Switches debugging on. Leaves compile-time optimizations untouched.

**profile**
Switches debugging on. Leaves compile-time optimizations untouched.

**release**
Switches debugging off and strips the debug symbols out of the final build.
