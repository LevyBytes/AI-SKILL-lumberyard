# Multiplayer Sample: Multiplayer Sample, Building and Running the Sample, MultiplayerLobby, Game Overview

<a id="source-multiplayer-sample"></a> <a id="source-multiplayer-sample-1"></a> <a id="source-building-and-running-the-sample"></a> <a id="source-multiplayerlobby"></a> <a id="source-game-overview"></a>

How to assemble and lay out multiplayer games built on the assorted features of the [GridMate networking](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-intro.md) library is what the Multiplayer sample teaches. This new preview tries to fold in as many GridMate features as it can without claiming to be exhaustive; think of it instead as an evolving snapshot of where the networking library stands right now. Because of that, features may come and go over the sample's life — added to broaden what it does, or dropped to keep things tight.

### Building and Running the Sample

Work through the steps below to build and run the sample.

**To build and run the Multiplayer sample**

1. In the Project Configurator, make **MultiplayerSample** the active project.

1. Run the following command:

```
   lmbr_waf configure
```

1. Run the command below, which builds the entire profile for whichever Visual Studio version you have.

```
   lmbr_waf build_win_x64_vs2017_profile -p all
```

1. Launch the `MultiplayerSampleLauncher.exe` file out of your default bin directory.
   + For Visual Studio 2017, use the `Bin64vc141.Dedicated` directory.
   + For Visual Studio 2019, use the `Bin64vc142.Dedicated` directory.

### MultiplayerLobby

GridMate networking drives the multiplayer lobby this level demonstrates. As it stands, the level handles these tasks:
+ Creates a server
+ Displays a list of servers on the local LAN
+ Connects to a server

**To create a server**

1. Type a server name into the **Create a Server** form.

1. Click **Create Server**.

Hosting begins and the chosen map loads.

**To connect to a server**

1. Locate your server in the server browser list. Should it not show up, click **Refresh**.

1. Pick your server by clicking the row carrying its name.

1. Click **Connect**.

### Game Overview

At heart the Multiplayer sample is an arcade space shooter. Every player pilots a ship through a sprawling asteroid field, weaving among the rocks and trying to wreck as many as they can to climb the scoreboard. Taking out rival players earns bonus points, while each death costs you some. On top of the danger from asteroids and other players, gravity wells dotted across the map can pull players in and pin them — and getting caught in one kills you on the spot.

Every time a ship spawns, one of three ship types is handed out at random:
+ **Fighter** – A middle-of-the-road space ship.
+ **Speeder** – Quicker and nimbler than the rest, though that comes at the cost of durability.
+ **Rammer** – A tougher, weaponless ship made for plowing into asteroids to break them apart. It's fast but handles poorly.

Destroying certain asteroids drops collectibles that grant a brief power-up bonus. Those power-ups cover things like extra damage versus particular targets, a longer power-up duration, and added protection from certain damage sources.
