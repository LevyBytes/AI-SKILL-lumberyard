# Configure Lumberyard projects for Android: Serving assets over the Virtual File System (VFS), Custom Android manifests

<a id="source-serving-assets-over-the-virtual-file-system-vfs"></a> <a id="source-custom-android-manifests"></a>

In Lumberyard's early development phase, and for anyone whose asset workflow demands live reloading, the Virtual File System (VFS) streams assets onto a device straight from your dev machine. Acting as a proxy, the Asset Processor is what your Android device dials into for fresh assets. Whenever a product asset gets rebuilt by the Asset Processor, it's pushed to the device and reloaded there. Initial asset deployments aren't the VFS's job — your build configuration's asset mode still governs those — only reloads are.

**To turn on VFS**

1. In a text editor, open the file `lumberyard_install_dir\dev\bootstrap.cfg`.

1. Switch on Asset Processor VFS support by setting `remote_filesystem` to `1`.

```
   remote_filesystem=1
```

1. Set the VFS connection information by editing the `remote_ip`, `remote_port`, and `white_list` values. With an Asset Processor running locally, both the remote IP address and allow list should read `127.0.0.1`. The Asset Processor's default port is `45643`.

```
   remote_ip=127.0.0.1
   remote_port=asset_processor_port
   white_list=127.0.0.1
```

1. Set up the Lumberyard engine so it connects to the VFS and boots without some assets preloaded.

```
   connect_to_remote=1
   wait_for_connect=0
```

1. Set up how the device reaches the shader compiler. Either start the Shader Compiler yourself, or route traffic to it through the Asset Processor.
   + **Connect directly to shader compiler** – See [Connect to the Shader Compiler](../build-and-deploy-your-project-for-android/connect-to-the-shader-compiler.md) for instructions.
   + **Connect to Asset Processor** – Edit the Android configuration to use the Asset Processor's shader compiler process.

1. In a text editor, open the file `lumberyard_install_dir\dev\system_android_es3.cfg`.

1. Set `r_AssetProcessorShaderCompiler` to a value of `1`.

```
   r_AssetProcessorShaderCompiler=1
```


1. Set up port forwarding from the device over to the Asset Processor.

```
   adb reverse tcp:45643 tcp:45643
```

1. Rebuild your Lumberyard project for Android and push it to the device.

After this, launching your Lumberyard project has it reach back to the Asset Processor host to do live asset reloads over the VFS.

### Custom Android manifests

For every Android application, Google wants a list of the activities the application will carry out and which device capabilities it requires. Say your project draws on an Android device's live location data — then you have to ensure it holds the right permissions to gather data at the proper intervals and with the proper location precision. Since a Lumberyard project is built from many components, the build tools collect multiple manifests during the build and merge them into one.

Pull in a gem or other component that demands special device access, or that runs its own Android [Activity] or [Intent], and that gem needs an Android manifest file. For the build system to pick it up, the file has to meet this criteria:
+ The file must be named `AndroidManifest.xml` and conform to the [Android manifest format].
+ The gem or module's `wscript` build file must include `android_manifest_path` as a key in the gem definition that's passed to the build system. The value of this key should be the **absolute** path to the directory containing the manifest.

Consider the [microphone gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-microphone.md), for example — it leans on an Android manifest to grant your project microphone access. The snippet below, from the microphone gem's `wscript`, defines how the Android manifest file gets located. This excerpt wires the gem to use the manifest at `lumberyard_install_dir\dev\Gems\Microphone\Code\Source\Android\AndroidManifest.xml`.

```
def build(bld):
    manifest_src_root = bld.path.make_node(os.path.join('Source', 'Android'))

    kw_dict = dict(
        # ...
        android_manifest_path = [ manifest_src_root.abspath() ],
        # ...
    )

    bld.DefineGem(
        **kw_dict
    )
```

For more on the gem building system and working with `wscript` files, see [Gem Structure](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-structure.md) and [Waf Module Files (wscript)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-module-files-wscript.md). For more background on Android manifests — their purpose and how to lay out their contents — see the [official Android documentation].

Prerequisites: [owning Configure Lumberyard projects for Android context](handling-assets-on-android.md).
