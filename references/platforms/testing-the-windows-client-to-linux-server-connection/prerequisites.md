# Testing the Windows Client to Linux Server Connection

<a id="source-testing-the-windows-client-to-linux-server-connection"></a> <a id="source-testing-the-windows-client-to-linux-server-connection-1"></a> <a id="source-prerequisites-2"></a> <a id="source-start-the-server"></a> <a id="source-configure-the-server-remotely"></a>

****

| --- |
| This feature is in preview release and is subject to change. |

Once you've built the Windows client and Linux server, give the connection a test to confirm it all runs smoothly. This topic walks through launching your server, gathering connection details, using the remote console on Windows to manage the link, and joining your game client to the server.

### Prerequisites

Work through the tasks below to test your server setup.
+ Finish the steps in Deploy a Lumberyard multiplayer project's server on Linux.
+ Obtain the *public* IP address (not the DNS name) of your Linux server.
+ Obtain the *public* IP address of your client machine.
+  Permit outbound TCP connections from Windows 10 to your Linux server on port `4600`, plus outbound UDP connections on port `33435`. If configuring Windows firewall for outbound connections is new to you, refer to the Microsoft Windows Firewall documentation.
+  Permit inbound TCP connections on Linux on port `4600`, plus inbound UDP connections on port `33435`. On an Amazon EC2 instance, follow the instructions for Authorizing inbound traffic on Linux. For your own standalone Linux server or Windows Subsystem for Linux (WSL), check your distribution's documentation on opening the firewall for the client connection.

**Important**
 Your network may bring other factors into play that need extra setup — a corporate firewall, proxy, or VPN, say — which you should go over with your system administrator while preparing to test.

### Start the server

With the server configured to take connections, launch the dedicated server before you start the client.

**To start the server**

1. In a terminal, move into the `absolute_path_to_unarchive_location/dev/BinLinux64.Dedicated` directory.

1.  Copy over the resources you built on Windows into the build directory. For everything to work, the working directory you start the server from has to hold the project's configuration information along with the `multiplayersample` directory that contains the `.pak` asset bundles.

```
   cp -r ../MultiplayerSample_pc_Paks_Dedicated/* ./
```

1.  Verify the correct project is bootstrapped. Edit the `absolute_path_to_unarchive_location/dev/BinLinux64.Dedicated/bootstrap.cfg` file so that `sys_game_folder` reads `MultiplayerSample`.

```
   sys_game_folder=MultiplayerSample
```
**Note**
 You may notice `^M` at the end of each line in `bootstrap.cfg`. That means the file uses Windows-style rather than Linux-style line endings. It has no bearing on whether the Lumberyard dedicated server can load the bootstrap file, and you don't need to preserve the line-ending style when editing it.

1. Start the server.

```
   ./MultiplayerSampleLauncher_Server
```

### Configure the server remotely

With the server up, open the remote console and configure the server to begin hosting a game session.

1. Open the Remote Console on your Windows 10 machine; you'll find it at `lumberyard_install_dir\dev\Tools\RemoteConsole\RemoteConsole.exe`.

1. Inside the Remote Console, choose **Targets > PC**, then change the **Targets > Custom IP** setting to your Linux server's IP address.
Illustration: The upper half of the Remote Console window. The menu bar displays the tabs "Tools","Toggles", "Sliders", "Targets", "Generic", "WF1", "MacrosOther", "GamePlays", "Maps". The "Targets" menu is surrounded by a red box. The Targets dropdown lists platforms "PC", "Xenia", "Provo" followed by a text input field for "Custom IP". The "PC" dropdown item is surrounded by a red box. The "Custom IP" text input field is surrounded by a red box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/linux-test-windows-client-linux-server-connection.md)).

A successful connection to the dedicated server shows a green status light and the word **Connected** at the lower right of the window. Check that the IP address and port shown at the lower left line up with your server's location. Should a client instance already be running, the remote console tries to connect to that one first.
Illustration: The status bar for the Remote Console Window. On the far left is the text "Target: PC" followed by an obfuscated host and the port "4600". On the far right is "Status:", a green circle indicator, and the word "Connected". ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/linux-test-windows-client-linux-server-connection.md)).

1. Using the command line at the bottom of the window, issue commands to the server to begin the multiplayer session and load a map.

```
   mphost
   map multiplayersample
```

1. Close the remote console.
