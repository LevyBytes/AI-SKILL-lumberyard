# Tutorial: Getting Started with Multiplayer: Tutorial: Getting Started with Multiplayer, Prerequisites

<a id="source-tutorial-getting-started-with-multiplayer"></a> <a id="source-tutorial-getting-started-with-multiplayer-1"></a> <a id="source-prerequisites"></a>

This walkthrough takes you through building a basic multiplayer test game level. Along the way you'll bind an entity to the network and connect a client to the host. By the time you finish, you'll have a level holding a simple network-bound entity that's ready to run as a multiplayer game.

The tasks this tutorial covers are:
+ Create a level and add entities.
+ Bind an entity's **Transform** component to the network.
+ Connect a client to the server and verify network replication.

### Prerequisites

The assumptions for this tutorial are:
+ Amazon Lumberyard is installed.
+ You've set up a game project. For more information, see [Creating and Switching Game Projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md).
+ The **Multiplayer** gem is part of your game project. Lumberyard's [Project Configurator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md) is where you enable it. With the gem turned on, [build your project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).

**Note**
Visual Studio 2017 is used throughout this tutorial.

**Topics**
+ [Prerequisites](prerequisites.md)
+ [Step 1: Creating a Level and Adding a Sphere and a Box](creating-a-level-and-adding-a-sphere-and-a-box.md)
+ [Step 2: Binding Sphere Transform Components to the Network](creating-a-level-and-adding-a-sphere-and-a-box.md)
+ [Step 3: Connecting a Client to the Server](connecting-a-client-to-the-server.md)
+ [Related Tasks and Tutorials](connecting-a-client-to-the-server.md)
+ [Configuring the Multiplayer Sample for Amazon GameLift](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-multiplayer-gs-gamelift.md)
