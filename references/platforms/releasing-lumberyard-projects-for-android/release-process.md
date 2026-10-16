# Releasing Lumberyard projects for Android: Release process

<a id="source-release-process"></a>

With your signing key set up and either dynamic content delivery configured or your asset-bearing OBBs in place, it's time to build your release!

1. Run `lmbr_waf configure` to regenerate your Android Studio project. This updates your project's Android configuration to flag it as building a release for public deployment to a store. With your project now in Distribution mode, the `--distro-key-pass` and `--distro-store-pass` arguments are required.

```
   lmbr_waf configure --distro-key-pass=key-password --distro-store-pass=store-password
```
**Important**
 During Distribution-mode configuration, the warning shown below is harmless to ignore. Your project is still set to use the right keystores and to do what's needed for a Google-Play-Store-ready APK.

```
   [WARN] The Distribution build environment is not currently supported in Android Studio, falling back to the Development build environment.
```

Should you have hand-edited your imported Android Studio project, look those edits over to be sure the project regeneration didn't undo anything your release depends on.

1. Switch off any development-time remote connections to the Shader Compiler and Asset Processor.

1. In a text editor, open the file `lumberyard_install_dir\dev\system_android_es3.cfg`.

1. Set `r_AssetProcessorShaderCompiler` to a value of **0**.

```
      r_AssetProcessorShaderCompiler=0
```


1. In a text editor, open the file `lumberyard_install_dir\dev\bootstrap.cfg`.

1. Set `remote_filesystem` to a value of **0**.

```
      remote_filesystem=0
```


1. Set `connect_to_remote` to a value of **0**.

```
      connect_to_remote=0
```


1. Save and close the file.

1. Confirm the Shader Compiler is up, reachable on the very network address and port you built shaders against during development. Unlike development builds, a **release** build relies on the `lumberyard_install_dir/dev/shadercachegen.cfg` configuration file to reach the Shader Compiler.

1. In a text editor, open `lumberyard_install_dir/dev/shadercachegen.cfg`.

1. Set the `r_ShaderCompilerServer` value to the IPv4 address of the shader server you used in development.

1. **When using the shader compiler on localhost (127.0.0.1):** Start the Shader Compiler server on your machine by launching it from `lumberyard_install_dir\dev\Tools\CrySCompileServer\x64\profile\CrySCompileServer.exe`.

1. With everything configured, it's time to build your release. Build with `lmbr_waf` and pass your distribution key information on the command line.

```
   lmbr_waf build_android_armv8_clang_release ^
           --distro-store-pass=distribution-keystore-password ^
           --distro-key-pass=distribution-key-password ^
           -p game_and_engine
```

Your APK, together with any OBBs you configured, can now be tested and uploaded to the Google Play Store! Here's where your build products end up.
+ **OBB files:** Located in `lumberyard_install_dir\dev`
+ **APK:** `lumberyard_install_dir\dev\BinAndroidArmv8Clang.Release\project-nameLauncher_w_assets.apk`

Inspect the APK's contents and you'll find the only assets inside are those needed to configure and launch the engine.


Prerequisites: [owning Releasing Lumberyard projects for Android context](configure-your-signing-key.md).
