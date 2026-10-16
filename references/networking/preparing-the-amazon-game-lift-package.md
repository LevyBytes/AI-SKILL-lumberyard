# Preparing the Amazon GameLift Package: Preparing the Amazon GameLift Package, Prerequisites, Prepare the GameLift package, Next steps

<a id="source-preparing-the-amazon-gamelift-package"></a> <a id="source-preparing-the-amazon-gamelift-package-1"></a> <a id="source-prerequisites-1"></a> <a id="source-prepare-the-gamelift-package"></a> <a id="source-next-steps"></a>

****

| --- |
| This feature is in preview release and is subject to change. |

Lumberyard can bundle and distribute your dedicated Linux servers across Amazon GameLift. Bringing your Lumberyard game together with GameLift means enabling the GameLift Gem and using the GameLift C++ SDK API to set up both your game server and client so they handle server sessions and client-application connections.

The remainder of this topic shows you how to get ready to build your GameLift package and carry out a basic deployment.

### Prerequisites

Finish the items below before you package and push your GameLift server.
+ Configure your AWS account for the GameLift service by following the GameLift - Setting Up instructions.
+ Put the AWS CLI on your Linux server, following the AWS CLI install instructions for Linux.
+ Build and run a trial deployment of your game server on a standalone Linux machine.
+ (Optional) Test client/server connectivity.

### Prepare the GameLift package

What follows shows you how to package the **MultiplayerSample** project for a trial deployment to GameLift. Once you're set to deploy your own game, modify the `MultiplayerSample_CreateGameLiftPackage.sh` script so it uses your project and its asset bundles.

1. On your Linux server, run the packaging script.

```
   ./MultiplayerSample_CreateGameLiftPackage.sh
```

1. Push your GameLift package up to AWS with the AWS CLI.

```
   aws gamelift upload-build --operating-system AMAZON_LINUX \
       --build-root "./GameLiftPackageLinux" \
       --name "your package name" \
       --build-version "your build version" \
       --region us-west-2
```
**Note**
To host your servers in another AWS Region, swap the `us-west-2` argument for the matching region identifier.

### Next steps

With your server package now uploaded to AWS, the following steps will get your game deployed across GameLift and set up more advanced configuration.
+ Set up a deployment fleet
+ Configure region-based queuing
+ Examine metrics and data
+ Secure your GameLift servers
