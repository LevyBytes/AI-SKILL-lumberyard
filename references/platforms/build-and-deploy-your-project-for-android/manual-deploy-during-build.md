# Build and deploy your project for Android: Manual deploy during build, Deploy with `lmbr_waf`, Next steps

<a id="source-manual-deploy-during-build"></a> <a id="source-deploy-with-lmbr_waf"></a> <a id="source-next-steps"></a>

Working from the command line with `lmbr_waf`, you govern deployments by tacking on arguments. When you're set to build for deployment, add `--deploy-android-executable=True --deploy-android-clean-device=True --deploy-android-replace-apk=True` to the invocation. Here's the command that deploys during a build:

```
lmbr_waf build_android_armv8_clang_profile -p game_and_engine ^
    --deploy-android-executable=True ^
    --deploy-android-clean-device=True ^
    --deploy-android-replace-apk=True
```

While testing and developing early on, only push to a device once you've verified that your asset settings, the device's network configuration, and the rest of the build configuration suit your project. Fresh APKs need pushing only when you change configurations, edit code, or add gems.

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md).

### Deploy with `lmbr_waf`

If your game and engine are already built and current, a deployment can run without any build. A deploy-only operation refreshes a device's assets so you can test and preview them, skipping the cost of a full rebuild. You're even free to switch the asset deployment type ahead of a manual deployment.

The `deploy_android_armv8_clang_profile` command carries out deployments. Going this route, be sure to drive the `--deploy-android-*` arguments to spell out exactly what gets cleaned and which assets or binaries land on the device. As a rule, when assets are all you're refreshing, steer clear of cleaning assets off the device and leave the binaries alone. The command below shows an asset-only update:

```
lmbr_waf deploy_android_armv8_clang_profile -p all ^
    --deploy-android-executable=False ^
    --deploy-android-clean-device=False ^
    --deploy-android-replace-apk=False
```

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md).

### Next steps

Now that your Lumberyard project builds and runs on an Android device, dig into mobile-specific design considerations and what releasing to the Google Play Store involves.
+ [Design Considerations for Creating Mobile Games Using Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-design-considerations.md)
+ [Lumberyard Performance Tuning Guidelines for Mobile Devices](../lumberyard-performance-tuning-guidelines-for-mobile-devices/art-guidelines.md)
+ [Updating Graphics Settings for Android and iOS](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-android-updating-graphics-settings.md)
+ [Releasing Lumberyard projects for Android](../releasing-lumberyard-projects-for-android/configure-your-signing-key.md)


Prerequisites: [owning Build and deploy your project for Android context](connect-to-the-shader-compiler.md).
