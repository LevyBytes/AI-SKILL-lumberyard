# Using Virtual File System with iOS: Running the VFS Build

<a id="source-running-the-vfs-build"></a>

Run the VFS build on your macOS computer.

**To run the VFS build**

1. Do the following to update the bootstrap configuration settings:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `bootstrap.cfg` file.

1. Do the following:

1. Set `remote_filesystem` to **1**.

1. Set `ios_connect_to_remote` to **0**.

1. Set `ios_wait_for_connect` to **1**.

1. Build and launch your game for iOS with Xcode. For instructions, see [Creating a Release App](../creating-a-release-app/preparing-your-code.md).

1. Verify that Asset Processor displays an iOS connection on the **Connections** tab, and that your game runs on the device.
**Note**
When the device can't be reached or no connection shows in Asset Processor, stop the game, unplug and replug the device, and begin again from step 1. An interrupted remote shader compile can leave malformed shaders cached on your Windows computer, and those can break later VFS runs. To clear it up, delete the `lumberyard_version\dev\Cache\game_project_name\ios\user\` directory on your Windows computer. Then restart the shader compiler.


Prerequisites: [owning Using Virtual File System with iOS context](prerequisites.md).
