# Using Virtual File System with iOS: Using Virtual File System with iOS, Prerequisites, Setting up VFS

<a id="source-using-virtual-file-system-with-ios"></a> <a id="source-using-virtual-file-system-with-ios-1"></a> <a id="source-prerequisites-1"></a> <a id="source-setting-up-vfs"></a>

For assets that change often, set up Asset Processor on your macOS computer to serve them to your iOS app over the virtual file system (VFS). Edit an asset and it reloads on its own, no app restart needed. Loads may run slower this way, since assets come straight from your computer instead of off the mobile device.

### Prerequisites

Before you can use VFS with iOS, [download the usbmuxconnect package] and save it somewhere on your macOS computer.

### Setting up VFS

On your macOS computer, configure VFS so iOS asset processing works.

**To set up VFS on a macOS computer**

1. Do the following to configure Asset Processor for iOS:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `AssetProcessorPlatformConfig.ini` file.

1. Remove the preceding semicolon to uncomment `ios=enabled`.

```
      [Platforms]
      pc=enabled
      ;es3=enabled
      ios=enabled
```


1. Save the file.

1. Do the following to update the bootstrap configuration settings:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `bootstrap.cfg` file.

1. Do the following:

1. Set `remote_filesystem` to **1**.

1. Set `ios_connect_to_remote` to **0**.

1. Set `ios_wait_for_connect` to **1**.

1. Set `white_list` to the IP address of your macOS computer.
**Note**
Edit the existing entries rather than adding duplicates of them.

1. Do the following to modify the system configuration file:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `system_ios_ios.cfg` file.

1. Set the `r_AssetProcessorShaderCompiler` console variable to **1**.

1. Save the file.

1. Do the following to connect Asset Processor to the iOS device through the local host:

1. Navigate to the `lumberyard_version\dev\BinMac64` directory and launch Asset Processor.

1. In Asset Processor, on the **Connections** tab, click **Add Connection**.

1. For the new connection, select the **Auto Connect** check box. You can leave the default values for **IP** and **Port**.

1. In a Terminal window, navigate to the location where you saved the usbmuxconnect package.

1. Type the following: `./itnl --iport 22229 --lport 22229`

1. Verify that Asset Processor displays one entry on the **Connections** tab with a status of **Connected**.
**Note**
Should a bind error appear, reboot your macOS computer and try once more.
