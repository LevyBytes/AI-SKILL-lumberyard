# Adding IP Addresses to Allow Access to the Asset Processor and Remote Console

<a id="source-adding-ip-addresses-to-allow-access-to-the-asset-processor-and-remote-console"></a> <a id="source-adding-ip-addresses-to-allow-access-to-the-asset-processor-and-remote-console-1"></a>

Lumberyard relies on the Asset Processor, a networked application, to turn source assets into assets the game engine can use. So that an external device can reach the Asset Processor, register that device's IP address (Android or iOS) in the **white_list** entry of the `bootstrap.cfg` file (found in the `lumberyard_version\dev` directory).

For sending commands to and reading output from a live game engine, Lumberyard provides the networked Universal Remote Console. To grant remote console access to a game instance running on your external device, add the IP address of the computer that hosts the remote console to the **log_RemoteConsoleAllowedAddresses** list in the matching configuration file (found in the `lumberyard_version\dev` directory):
+ Android – `system_android_es3.cfg`
+ iOS – `system_ios_ios.cfg`

Make these allowed-IP edits to the configuration file before pushing your game out to the external device.
