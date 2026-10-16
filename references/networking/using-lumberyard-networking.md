# Using Lumberyard Networking: Using Lumberyard Networking

<a id="source-using-lumberyard-networking"></a> <a id="source-using-lumberyard-networking-1"></a>

GridMate, Lumberyard's networking system, was built to use bandwidth efficiently and keep communication latency low. With GridMate's replica framework you can keep objects in sync over the network. Its session management hooks into the major online console services and handles peer-to-peer and client-server topologies along with host migration. GridMate further supports in-game achievements, leaderboards, and cloud-saved games via third-party social services like Steam. For a walkthrough of standing up a multiplayer project, see [Multiplayer Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced.md).

What follows covers the pieces that make up your Amazon Lumberyard game networking environment along with what you need to set it up. For details on a networking diagnostic tool, see [Profiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-intro.md).

**Topics**
+ [Tutorial: Getting Started with Multiplayer](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-multiplayer-gs.md)
+ [Overview](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/networking-overview.md)
+ [Synchronizing Game State Using Components](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-synchronizing-game-state-using-components.md)
+ [Synchronizing Game State Using Scripts](synchronizing-game-state-using-scripts.md)
+ [Using Encryption](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-encryption-intro.md)
+ [Controlling Bandwidth Usage](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-bandwidth-control.md)
+ [Using Bit Packing in Lumberyard Networking](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-bitpacking.md)
+ [Setting up a Lobby](setting-up-a-lobby.md)
+ [Creating Dedicated Servers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-dedicated-server.md)
+ [Using the TCP Stream Driver](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-tcp-using.md)
+ [Using GridMate for Large-Scale Worlds](using-grid-mate-for-large-scale-worlds/the-relationship-between-replica-manager-and-interest-manager.md)
+ [Using Amazon GameLift](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-gamelift-using.md)
+ [Useful Console Commands](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-console-commands.md)
