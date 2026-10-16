# Tutorial: Getting Started with Multiplayer: Step 3: Connecting a Client to the Server, Related Tasks and Tutorials

<a id="source-step-3-connecting-a-client-to-the-server"></a> <a id="source-related-tasks-and-tutorials"></a>

Here you'll learn how to attach a client to the server instance and then watch your networked sphere behave.

**To connect a client game to the host game**

1. In Lumberyard Editor, choose **Game**, **Export to Engine**, or hit **Ctrl+E**, to export your level.

1. Launch the game launcher out of the `Bin` directory you're working from. Your launcher is named `your_game_project_nameLauncher.exe`.

For Visual Studio 2017, that directory is `lumberyard_version\dev\Bin64vc141\`.

For Visual Studio 2019, that directory is `lumberyard_version\dev\Bin64vc142\`.

1. Hit the **`** key (just above **Tab**) to bring up the console.

1. Enter the command map *MultiplayerTutorial*, where *MultiplayerTutorial* stands in for the name of the level you want to load.

1. Hit the **`** key to bring up the console. Enter the command mphost so your client hosts a network session.

1. Slide the first launcher window aside so the second one will be visible. Using the launcher once more, open a second copy of the game. Hit the **`** key to bring up the second console.

1. Enter the command sv_port 0 to point the client port at `0` (the ephemeral port).
**Note**
On one machine, only a single process may bind to a given port. So, to run more than one game process on the same machine (as this multiplayer sample does), ephemeral ports are required. The `sv_port` console variable picks the local machine's UDP port for the multiplayer sample, and `0` selects the ephemeral port. That lets two clients on the same machine communicate.

1. Enter the command mpjoin to join the host game. The sphere should appear synchronized by location on the client, whereas the box stays desynchronized and ends up at different locations on the client and the host.

You've now built a simple networked level successfully. From here you can use the **Network Binding** component to link clients to servers and keep entity transforms in sync.

### Related Tasks and Tutorials

You've put together a basic networking sample to watch networking take effect in Lumberyard. To learn what more you can fold into your game, see the following:
+  [Configuring the Multiplayer Sample for Amazon GameLift](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-multiplayer-gs-gamelift.md)
+ [Using Amazon GameLift]


Prerequisites: [owning Tutorial: Getting Started with Multiplayer context](prerequisites.md).
