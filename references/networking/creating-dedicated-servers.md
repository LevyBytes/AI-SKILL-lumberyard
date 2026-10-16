# Creating Dedicated Servers: Creating Dedicated Servers, Resources to Include, Client and Server, Waf Build Configuration, Linux Support

<a id="source-creating-dedicated-servers"></a> <a id="source-creating-dedicated-servers-1"></a> <a id="source-resources-to-include"></a> <a id="source-client-and-server"></a> <a id="source-waf-build-configuration"></a> <a id="source-linux-support"></a>

Lumberyard lets you produce a game build that runs on a headless dedicated server. Such a build leaves out the packages and modules a headless server has no use for, which gives it a smaller compiled footprint.

### Resources to Include

Whatever resources the game needs to run on the client must go into the package you build for the dedicated server. Lumberyard's asset pipeline can drop resources the server doesn't need. For details, see [Configuring the Asset Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring.md).

### Client and Server

Unlike Amazon GameLift, which divides sessions between client and server, Lumberyard does not. The recommendation is to keep critical server logic off of clients and to leave client data out of the server package.

### Waf Build Configuration

To turn out a dedicated server build for local use or for upload to Amazon GameLift, append the `_dedicated` label to your Waf build configuration. For more on setting up the dedicated server with Waf, see [Creating a Dedicated Server](multiplayer-sample/creating-a-dedicated-server.md). That topic sits inside the [Multiplayer Sample](multiplayer-sample/building-and-running-the-sample.md), which includes a dedicated-server example.

### Linux Support

There's a Linux build of the dedicated server in Lumberyard. To learn how to compile and build dedicated server packages on Linux, see [Creating Lumberyard Executables for Linux](../platforms/creating-lumberyard-executables-for-linux.md).
