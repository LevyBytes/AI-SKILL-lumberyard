# Releasing Lumberyard projects for Android: Create expansion files (OBBs)

<a id="source-create-expansion-files-obbs"></a>

**Warning**
 As of Lumberyard version v1.21 and later, the resource compiler job that builds OBB files doesn't ship with the Lumberyard installer. [Download the Android_MakeObb job file] and drop it into the `lumberyard_install_dir/dev/Code/Tools/RC/Config/rc` directory before continuing.
 The `MakeObb` job rides on Lumberyard's older asset management system; the job itself is where you spell out which project-specific resources go into the OBB expansions and which stay out.

The Google Play Store sets limits on how applications may be distributed. An Android application package (APK) tops out at 100MB in size. To ship something larger, lean on either [dynamic content delivery](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-dc-manager.md) or Android expansion files. The Lumberyard engine already knows how to download, check, and extract expansion files — all you do is create them. Google Play takes two separate OBB files, `main` and `patch`, each capped at 2.0Gb.

How you package your application weighs heavily when releasing to the Google Play Store. Before going on in this section, we recommend reading the [Android Developer documentation for APK expansions].

**Note**
 Keep in mind that these restrictions belong **only** to the Google Play Store. Shipping your application to a different Android storefront or install service means reading that channel's own documentation and grasping what it requires.

If APK expansions are how you've decided to distribute, the steps below set your project up to build OBBs and adjust the engine code so it favors loading loose files pulled from the OBB over hunting for assets within pak files.

1. In Windows Command Prompt or Windows Explorer, navigate to the `lumberyard_install_dir\dev\Code\Tools\RC\Config\rc` folder.

1. Copy the file `RCJob_Generic_Android_MakeObb.xml` to a new file named `RCJob_project-name_Android_MakeObb.xml`.

1. In a text editor, open the file `lumberyard_install_dir\dev\project-name\project.json`.

1. Apply the edits below to the file.

1. If it isn't already, set `app_obfuscator_salt` to a random Base64 string.

1. To enable building main OBB files, set `use_main_obb` to `"true"`.

1. To enable building patch OBB files, set `use_patch_obb` to `"true"`.

1. Set `rc_obb_job` to `RCJob_project-name_Android_MakeObb.xml`.

```
   {
       ...
       "android_settings": {
           "package_name"  : "com.examples.project-name",
           "version_number": 1,
           "version_name"  : "1.0.0",
           "orientation"   : "landscape",
           "app_obfuscator_salt" : "MY_OBFUSCATOR_SALT_BASE_64",
           "use_main_obb" : "(true | false)",
           "use_patch_obb" : "(true | false)",
           "rc_obb_job" : "RCJob_project-name_Android_MakeObb.xml"
       }
   }
```

1. Save and close `project.json`.


Prerequisites: [owning Releasing Lumberyard projects for Android context](configure-your-signing-key.md).
