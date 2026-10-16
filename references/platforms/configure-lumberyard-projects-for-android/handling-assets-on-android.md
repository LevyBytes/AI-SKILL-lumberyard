# Configure Lumberyard projects for Android: Configure Lumberyard projects for Android, Handling assets on Android, Loose modes, Packed modes

<a id="source-configure-lumberyard-projects-for-android"></a> <a id="source-configure-lumberyard-projects-for-android-1"></a> <a id="source-handling-assets-on-android"></a> <a id="source-loose-modes"></a> <a id="source-packed-modes"></a>

On top of the [system-wide configuration requirements](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md) for building on Android, Amazon Lumberyard also wants a few project-specific settings. Beyond feeding in things like values for the [Android Manifest], these settings govern whether the application can reach the shader compiler, plus the way its assets land on the device. The Asset Processor's Virtual File System (VFS) even lets you reload assets on-device the moment they change.

Covered here are the basics of readying your project to work with Android. For all of the available settings, see [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md).

**Important**
 Since project settings affect how your application talks to certain services on the Asset Processor host and alter the Android manifest, changing any of them for your project means a rebuild.

**Topics**
+ [Handling assets on Android](handling-assets-on-android.md)
+ [Serving assets over the Virtual File System (VFS)](serving-assets-over-the-virtual-file-system-vfs.md)
+ [Custom Android manifests](serving-assets-over-the-virtual-file-system-vfs.md)

### Handling assets on Android

Working with Android in Lumberyard can get fiddly thanks to the Android platform's restrictions, which shape how Android application packages (APKs) get built and deployed. Because the asset deployment configuration you choose can sway development-time performance a great deal, take care to settle on the one that suits your case. This section breaks down what options exist, when each fits best, and how to set your Lumberyard project up to support each.

Available for deploying assets to devices are these asset modes:
+ `configuration_default` — the build configuration dictates how assets get packed:
  + Under the **debug** and **profile** configurations, `loose_files` mode applies.
  + Under the **release** and **performance** configurations, `project_settings` mode governs how assets, the APK, and any OBB files get built.
+ `loose_files` and `loose_paks` — assets stay *loose*, meaning they're copied onto storage media. For more information about loose files, see [Loose modes](handling-assets-on-android.md).
+ `apk_files` and `apk_paks` — assets are *packed*, meaning they ride inside your APK. For more information about packed files, see [Packed modes](handling-assets-on-android.md).
+ `project_settings` — the configuration drives how assets get packed.

To set which asset mode your deployments use, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = [ configuration_default | loose_files | loose_paks | apk_files | apk_paks | project_settings ]
```

### Loose modes

Under *loose files* mode (`loose_files` or `loose_paks`), none of your assets get folded into the APK. Assets instead land directly on the Android device's storage media, where the Lumberyard engine reads them at runtime. With `loose_paks`, assets first go into a `.pak` file and are then pushed to the device.

For everyday development — iterating fast on assets and pushing updates to the device — a loose files mode is most likely your fit.

Going loose, we suggest `loose_files` to ease manual inspection of the device's SD card and speed up on-demand asset deployments, trading off a small performance hit on the very first asset load. To point your deployments at loose files mode, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = loose_files
```

### Packed modes

Whereas plenty of Lumberyard situations equate packed assets with `.pak` files, the *packed assets* (`apk_files` and `apk_paks`) modes tuck your assets into the deployed APK, optionally dropping them into a `.pak` first. The result is sometimes called a *packed APK* — a nod to the assets being packed into the APK rather than shipped separately.

Bundling your assets into an APK lets you deploy a single artifact, which makes these modes great for building APKs to hand out for testing or previews.

Going packed, we suggest `apk_paks`, which brings some performance improvements. To point your deployments at packed assets mode, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = apk_paks
```

**Tip**
 For large-scale automated testing across many devices, build packed APKs and send them off to [AWS Device Farm].
