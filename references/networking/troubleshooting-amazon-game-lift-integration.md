# Troubleshooting Amazon GameLift integration

<a id="source-troubleshooting-amazon-gamelift-integration"></a> <a id="source-troubleshooting-amazon-gamelift-integration-1"></a> <a id="source-fleets-failing-to-go-active"></a> <a id="source-clients-unable-to-connect"></a> <a id="source-additional-information"></a>

Lean on the information below to diagnose and resolve the common problems you may run into while working with Amazon GameLift.

**Topics**
+ [Fleets failing to go active](troubleshooting-amazon-game-lift-integration.md)
+ [Clients unable to connect](troubleshooting-amazon-game-lift-integration.md)
+ [Additional information](troubleshooting-amazon-game-lift-integration.md)

### Fleets failing to go active

Start by signing in to the Amazon GameLift console and reviewing the fleet's events for more detail on what went wrong. From there you can inspect the install script's output and learn more about where GameLift is running into trouble.

**Missing dependencies**
A process that fails at launch most likely points to dependencies you didn't package or install for the server. On Windows that usually means absent dynamic link libraries (DLLs). Check the following:
+ Check your `install.bat` or `install.sh` output. Ensure that the script installed what was required to run on GameLift.
**Note**
For Windows fleets, debug builds of the dedicated server will fail on launch, since they require debug Visual Studio Redistributables which Lumberyard cannot provide. Consider using profile builds instead on GameLift.
**Note**
For Linux fleets, look at the `MultiplayerSample_CreateGameLiftPackage.sh` script to see how to generate an `install.sh` for use on Amazon Linux 2.
+ Remote into the fleet and ensure that the `bootstrap.cfg` is correct. Many failures can be caused by a misconfigured bootstrap. Try manually running the process to discover what might be missing on launch.
+ If you are using Windows to prepare packages for Linux development, ensure that the box marked **Setup for Linux Dedicated Server** is selected in the Setup Assistant, otherwise GameLift integration files can be missing. This is a requirement for using `MultiplayerSample_LinuxPacker.bat`, for example.

**Crashing process**
When your process crashes, remote into the fleet and read the server logs to track down what caused it. Lumberyard logs to either `C:\Game\user\log` (Windows) or `/local/game/user/log` (Linux).

**Not responding to GameLift callbacks**
Make sure your process answers GameLift's callbacks, the health check callback above all. If it isn't responding, confirm your Amazon EC2 instance isn't CPU-bound or memory-bound, either of which can leave the server unstable or sluggish. Try lowering the number of concurrent servers per instance, or move to a larger EC2 instance.

### Clients unable to connect

When your clients can't reach the server, check these configurations:
+ Ensure that the expected server fleet port(s) are open in Amazon GameLift. This can be checked from the fleet console and the CLI.
+ Ensure that your server is listening on the port reported to GameLift via the `ProcessParameters` object passed to `ProcessReady()`.
+ Ensure that your clients do not have the `sv_port` cvar set to something unexpected. We recommend that you leave this at the ephemeral port.
+ If you are using **MultiplayerSample** as a basis for your fleets, verify that the server and client have the same self-signed certificate. You must use a consistent certificate across clients and server fleets. For more information about self-signed certificates, see [About Self-Signed Certificates in the Multiplayer Sample](multiplayer-sample/creating-a-dedicated-server.md).
+ Verify that `gm_netsec_enable` is consistent between your clients and fleets. It is on by default for the dedicated server, but you can turn it off by passing `+gm_netsec_enable 0` in the startup params.

### Additional information

For more troubleshooting tips and information, see the topics below:
+ [Debug GameLift fleet issues]
+ [Accessing GameLift fleet instances remotely]
+ [Testing your GameLift integration]
+ [Multiplayer Sample troubleshooting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-troubleshooting)
