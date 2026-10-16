# Set up your environment to develop for Android with Lumberyard: Build system setup, Next steps

<a id="source-build-system-setup"></a> <a id="source-next-steps"></a>

With Android support now switched on in Lumberyard, the build system still needs configuring so it picks up your project and turns out Android (`es3`) assets.

1. In a text editor, open the file `lumberyard_install_dir\dev\_WAF_\user_settings.options`.

1. In the configuration file's `[Game Projects]` section, edit `enabled_game_projects` so it includes the project you want to build for Android. This value is a comma-separated list of the projects to generate Android targets for during configuration. Either clear the existing values out, or tack your project's name onto what's there. Say you wanted `SamplesProject`, `MultiplayerSample`, and your own project switched on:

```
   [Game Projects]
   enabled_game_projects = SamplesProject, MultiplayerSample, your-project-name
```

1. Save and close the file.

1. In a text editor, open the file `lumberyard_install_dir\dev\AssetProcessorPlatformConfig.ini`.

1. Remove the semicolon to uncomment `es3=enabled`.

```
   [Platforms]
   ;pc=enabled
   es3=enabled
   ;ios=enabled
   ;osx_gl=enabled
```

1. Save and close the file.

1. Start the Asset Processor to compile any existing assets for use on Android.

1. See whether the Asset Processor is already up — pop open the Windows system tray and hunt for its icon.
`Illustration: The expanded Windows system tray. The icon for the Lumberyard Asset Processor is surrounded by a colored box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md)).(images/platforms/android/ap-tray-icon.png)`

1. If it's running, a double-click on the tray icon brings up the Asset Processor window.

1. If the Asset Processor isn't running, launch it from `lumberyard_install_dir\dev\Bin64vc142\AssetProcessor.exe`.

1. Hold on until the Asset Processor finishes building all your assets for use with Android. When processing wraps up, its status line reads **Idle**.

### Next steps

With your Lumberyard environment now set up for Android, go on to configure, build, and deploy your project onto a device to test.
+ [Configure Lumberyard projects for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-configure-project.md)
+ [Build and deploy your project for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-build-deploy.md)


Prerequisites: [owning command, object or section context](overview.md).
