# Testing your Amazon GameLift Integration: Testing your Amazon GameLift Integration

<a id="source-testing-your-amazon-gamelift-integration"></a> <a id="source-testing-your-amazon-gamelift-integration-1"></a>

Ahead of standing up your first Amazon GameLift fleet, check your integration with **GameLift Local**. GameLift Local ships as part of the GameLift Server SDK download and runs as a Java process.

GameLift Local lets you exercise most of your GameLift integration, matchmaking being the exception. For the full list of details and other limits, consult the complete [Testing Your Integration] documentation in the Amazon GameLift Developer Guide.

The walkthrough below shows how to test **MultiPlayerSample** on Windows.

1. **Start GameLift Local.**

Open a command prompt window, move into the directory that holds the `GameLiftLocal.jar` file, and run it. GameLift Local listens for game-client requests on port 8080 by default. Pick a different port with the `-p` parameter, as the example below shows:

```
   java -jar GameLiftLocal.jar -p 9080
```
**Important**
Use the same port in the `gamelift_endpoint` cvar for the game client launcher.

As GameLift Local comes up, logs report that two local websockets opened — one for your game server, one for your game client or the AWS CLI. The logs keep reporting activity on both local servers, including the traffic to and from your game components.

1. **Start the MultiPlayerSample dedicated server.**

Open a fresh command window, move into the directory holding the game server, and launch it with these command-line options:

```
   MultiplayerSampleLauncher_Server.exe +sv_port 33435 +gamelift_start_server +map MultiplayerSample
```

Over in the GameLift Local console, log messages confirm that your game server connected to the GameLift Local service, brought up the GameLift Server SDK with `InitSDK()`, and called `ProcessReady()`. On success, you're set to host a game session.
**Tip**
For more on these and other calls, see [GameLift interactions].

1. **Start the MultiPlayerSample client.**

Launch the launcher with these command-line options:

```
   MultiplayerSampleLauncher.exe +sv_port 33435 +gamelift_fleet_id fleet-123 +gamelift_uselocalserver 1 +gamelift_endpoint 127.0.0.1:9080 +gamelift_aws_access_key any_string +gamelift_aws_secret_key any_string +gamelift_region us-west-2
```
**Note**
Notice that the `gamelift_uselocalserver` cvar is set to `1` to flag a local server, and the `gamelift_endpoint` cvar points at the local endpoint using the same port that started GameLift Local. Local testing needs no real AWS credentials, so any arbitrary string works for both the access key and the secret key.
