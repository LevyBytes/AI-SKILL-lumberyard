# Universal Remote Console: Universal Remote Console, Issuing Commands

<a id="source-universal-remote-console"></a> <a id="source-universal-remote-console-1"></a> <a id="source-issuing-commands"></a>

**Console** commands let you tweak and configure the Lumberyard runtime application. On a PC you can reach the **Console** straight from Lumberyard Editor or from the game, but on mobile platforms you'll need a separate Windows-based program, the Universal Remote Console. It uses the IP address of the machine running the Lumberyard game to reach a remote Lumberyard instance.

The Universal Remote Console runs on a PC and supports both Android and iOS. Put your mobile device and the PC on the same network, and set your firewall to let traffic pass through port 4600.

**To start the Universal Remote Console**

1. Run `lumberyard_version\dev\Tools\RemoteConsole\RemoteConsole.exe`

1. Click the **Full Log** tab to view what the Lumberyard logging system outputs.

**To connect to a Lumberyard game on a mobile device**

1. Within the `system_platform_asset.cfg` file, set the console variable `log_RemoteConsoleAllowedAddresses=[IP address]`, where IP address is the address of the machine on which the remote console runs.

For Android, use the `system_android_es.cfg` file.

For iOS, use the `system_ios_ios.cfg` file.

1. Save the file.

1. With the `.cfg` file updated, deploy the game out to your mobile devices.

For more information, see Deploy with Lumberyard Editor and Creating a Release App.

1. Restart the game if it's already running.

1. Within the Universal Remote Console, click **Targets** on the toolbar.

1. Type the device's IP address under **Custom IP**.

When your network supports assigning a fixed IP address to each device, the `params.xml` file can be edited to register the new target devices, as illustrated below. You'll find this file alongside Universal Remote Console in the same directory, and editing it is fine even while the application runs.

```
<Targets>
<Target name="PC" ip="localhost" port="4600"/>
<Target name="Android" ip="192.168.1.247" port="4600"/> 
</Targets>
```

That way you can pick from a device list rather than retyping the IP address every time. After a connection goes through, the status indicator in the lower right corner turns green.

### Issuing Commands

Into the **Type a command** box at the bottom of the window, type a command like those below. The control offers autocomplete and, for some commands (such as `map`), can surface the available options too.

Commands include the following:
+ `cl_DisableHUDText` – Disables HUD text
+ `g_debug_stats` – Enables gameplay events debugging
+ `r_DisplayInfo` – Displays rendering information
+ `r_ProfileShaders` – Displays profiling information for the shaders
