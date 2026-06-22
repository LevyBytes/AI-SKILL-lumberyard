# Multiplayer Gem Cvars, Process Life Management Gem, Rad Telemetry Gem, Scene Processing Gem ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Multiplayer Gem CVars; Process Life Management Gem; RAD Telemetry Gem; Scene Processing Gem; Compressing Your Gem; Creating a Gem; Creating a New Empty Gem; Script Canvas Gem; Testing Your Gem; Twitch v5 Gem; User Login Default Gem; Virtual Reality Gems; Enabling Gems; Twitch API Gem.

## Multiplayer Gem CVars

### Multiplayer Gem CVars

As a convenience, the Multiplayer Gem ships the console-variable commands below for trying out features or configurations.

### Client CVars

**mphost <port number>**
Spins up a `GridSession` on the local machine via the `LANSessionService`. The optional port number picks which port the grid session listens on.

**mpjoin <server address> <port number>**
Runs a `GridSearch` through the `LANSessionService` and connects to the first session it finds. Server address and port number are optional and help narrow the `GridSearch`.

**mpsearch**
Runs a `GridSearch` through the `LANSessionService`.

**mpdisconnect**
Drops the local client from whatever `GridSession` it's currently in.

**gm_version**
Sets the GridMate version number.

**gm_netsec_enable**
Controls whether connections use network-level encryption. `0` turns encryption off, `1` turns it on. For the multiplayer gem the default is `0` (off).
Within the **Multiplayer Sample**, `game.cfg` flips this to enabled.

**gm_netsec_private_key**
Names the PEM-format private-key file for a secure connection when `FileDataSource` serves as certificate manager. It supersedes anything already set in `FileDataSource`. With encryption on, this has to be set on the `GridSession` host as the session is created. It's switched off in release builds.

**gm_netsec_certificate**
Names the PEM-format private-key file for a secure connection when `FileDataSource` serves as certificate manager. It supersedes anything already set in `FileDataSource`. With encryption on, this has to be set on the `GridSession` host as the session is created. It's switched off in release builds.

**gm_netsec_ca**
Names the PEM-format CA Certificate file for a secure connection when `FileDataSoruce` serves as certificate manager. It supersedes anything already set in `FileDataSource`. A client must set this when attempting to join an encrypted `GridSession`. It's switched off in release builds.

**gm_netsec_verify_client**
Switches client verification on. Leave it off and only the server gets authenticated. Set it on the `GridSession` host. Default is `0`, off.

**gm_disconnectDetection**
Controls whether a given `GridSession` runs disconnect detection. Set it on the `GridSession` host. With it on, clients that miss the inquiry timeout window are dropped. Default is `1`, on.

**gm_disconnectDetectionRttThreshold**
An RTT ceiling, in milliseconds, beyond which an unresponsive connection is dropped. Default is `500`.

**gm_disconnectDetectionPacketLossThreshold**
A figure from 0 to 1 giving the share of packets a client may lose. Exceed that loss with a given client and its connection is dropped. Default is `0.3`.

**gm_recvPacketsLimit**
Caps how many packets per second an existing connection may receive. Default is `0` (no cap).

**gm_ipversion**
Picks the Internet protocol version. Allowed values are `IPv4` or `IPv6`. Default is `IPv4`.

**gm_securityData**
Provides the session's security data.

**gm_replicasSendTime**
Gives, in milliseconds, the gap between replica updates. A `0` ties the gap to the GridMate tick rate. Default is `0`.

**gm_replicasSendLimit**
Caps replica data sent per second. `0` means no cap. Default is `0`. Switched off in release builds.

**gm_burstTimeLimit**
Gives, in seconds, a window during which bandwidth capping is suspended. Should usage keep running past the replica send limit beyond that window, the sent amount is held to the send limit. Default is `10`. Switched off in release builds.

**gamelift_fleet_id**
Names the GameLift `FleetId` this client uses when launching `GameLiftSessionService`.

**gamelift_aws_access_key**
Names the AWS access key tied to the GameLift fleet.

**gamelift_aws_secret_key**
Names the AWS secret key tied to the GameLift fleet.

**gamelift_aws_region**
Names the AWS region tied to the GameLift fleet. Default is `us-west-2`.

**gamelift_endpoint**
Names the GameLift service endpoint. Default is `

**gamelift_alias_id**
Names the GameLift alias ID this client uses.

**gamelift_player_id**
Names the GameLift player ID tied to the client.

**gamelift_stop_client**
Halts the `GameLiftSessionService` and ends the current `GridSession`, if one is connected.

**gamelift_queue_name**
Names the GameLift queue this client uses when creating or joining a game session.

**gamelift_matchmaking_config_name**
Names the GameLift FlexMatch matchmaking configuration this client uses when being placed into a game session.

**sv_port *<local_port>***
Sets the local UDP port the socket initializes on. Default port is 30090. Set it to 0 to use the ephemeral port. This helps when connecting to a server on the same machine as the client.

### Server CVars

**gamelift_flexmatch_enable**
Tells the server process to turn on custom matchmaking backfill for FlexMatch.

**gamelift_flexmatch_onplayerremoved_enable**
Tells the server process to launch matchmaking backfill when a player is removed and an empty slot opens up.

**gamelift_flexmatch_start_delay**
A delay tacked onto the start of matchmaking backfill whenever a new game session is created.

**gm_netsec_enable**
Controls whether connections use network-level encryption. `0` turns encryption off, `1` turns it on. For the multiplayer gem the default is `0` (off).
Within the **Multiplayer Sample**, `game.cfg` flips this to enabled.

## Process Life Management Gem

### Process Life Management Gem

The Process Life Management gem is a worked example of reacting to the various application-lifecycle events the Lumberyard engine raises — letting you pause gameplay, show a modal splash screen, or run any other handling you need whenever your application gains or loses focus.

Even with this gem turned off, every system-specific event is reachable from C++ by connecting to the matching EBus. On top of those, Lumberyard emits platform-agnostic events as well, so the same handling can cover all the platforms it supports.

**Lumberyard Application Lifecycle Events**

| Lumberyard Application Lifecycle Events | [iOS] | [Android] |
| --- | --- | --- |
| OnApplicationConstrained | [applicationWillResignActive] | [onPause()] |
| OnApplicationUnconstrained | [applicationDidBecomeActive] | [onResume()] |
| OnApplicationSuspended | [applicationDidEnterBackground] | [onPause()] |
| OnApplicationResumed | [applicationWillEnterForeground] | [onResume()] |
| OnMobileApplicationWillTerminate | [applicationWillTerminate] | [onDestroy()] |
| OnMobileApplicationLowMemoryWarning | [applicationDidReceiveMemoryWarning] | [onLowMemory()] |

The `ProcessLifeManagementGem.h\ProcessLifeManagementGem.cpp` sample illustrates the workflow; the basic steps below are what you follow to start receiving process lifecycle events in a game of your own.

**To receive process lifecycle events in your game**

1. Make your class inherit from `AzFramework::ApplicationLifecycleEvents::Bus::Handler` (or, for events that are specific to one platform, from `AzFramework::[Ios|Android|Windows]LifecycleEvents::Bus::Handler`).

1. Provide overrides for whichever event functions you intend to handle:

```
   void OnApplicationConstrained(Event /lastEvent/) override;
   void OnApplicationUnconstrained(Event /lastEvent/) override;

void OnApplicationSuspended(Event /lastEvent/) override;
   void OnApplicationResumed(Event /lastEvent/) override
   ```

1. Attach to the event bus at the point where you want event delivery to begin, and remember to detach once you no longer need the events. The calls look like this:

```
   ApplicationLifecycleEvents::Bus::Handler::BusConnect();
   …
   ApplicationLifecycleEvents::Bus::Handler::BusDisconnect();
   ```

## RAD Telemetry Gem

### RAD Telemetry Gem

RAD Telemetry 3, from [RAD Game Tools], is a middleware product for instrumentation-based profiling and performance visualization. For licensees of RAD Telemetry, the RAD Telemetry Gem wires that product into Lumberyard as a ready-made RAD Telemetry 3 integration.

Think of this gem as a reference for hooking any instrumentation-based profiler into the engine. Nothing stops you from authoring your own gem around a different profiler while still reusing Lumberyard's built-in performance markers. The `Profiler.h` file under `/dev/Code/Framework/AzCore/AzCore/Debug` shows exactly how the RAD Telemetry Gem hooks into those existing markers.

**Note**
When the gem is turned off, or when the RAD redistributables for a given platform are missing, the profiling instrumentation simply falls back to compiling against Lumberyard's own performance markers.

**To enable the RAD Telemetry Gem**

1. Unpack the Telemetry redistributables you obtained from RAD Game Tools into `/Gems/RADTelemetry/External`. The result should mirror RAD's own layout, with these subdirectories:
   + `Dll`
   + `Lib`
   + `Include`
   + `Docs`
**Note**
On platforms where filenames are case-sensitive, remember that each of the subdirectory names listed above begins with a capital letter.
To build a project with this gem active, the target platform's static `lib` file has to be present in the `Gems\RADTelemetry\External\Lib` directory. Waf then builds with `AZ_PROFILE_TELEMETRY` defined globally and links the RAD Telemetry libraries for that platform. To support more platforms, edit `rad_telemetry.json` (found under `Gems\RADTelemetry\3rdParty`).

1. Unpack the RAD Telemetry Tools into `/Gems/RADTelemetry/Tools`. That set should contain `telemetry.exe` together with the license file you received from RAD.

1. Turn the RAD Telemetry Gem on for your project with the [**Project Configurator** to enable](gems-system-gems.md). Like every gem, it has to be enabled per project — gems are never enabled globally.

1. [Build your project](game-build-intro.md). RAD Telemetry only becomes active when you build with [`profile` (preferred) or `debug`](game-build-intro.md).

### Instrumenting Your Code

Alongside the gem, Lumberyard adds a family of scoped performance markers:
+ `AZ_PROFILE_FUNCTION` – Wraps a whole function, deriving the performance event name from the function name automatically.
+ `AZ_PROFILE_SCOPE` – Wraps a chosen local scope inside a function; here you supply the name yourself.
+ `AZ_PROFILE_SCOPE_DYNAMIC` – Builds a performance event name at runtime from a `printf`-style format string. Reach for the dynamic variant only when needed, since copying and transmitting the string over the network can add overhead.

Each scoped marker is really an object whose construction fires a `start` event and whose destruction fires a `stop` event, so early returns take care of themselves. Marking up code with the `AZ_PROFILE` events is the recommended approach, because it also lets you switch over to Driller for an alternative view of the profiling data.

Lumberyard additionally carries these older performance event markers:
+ `PROFILE_FUNCTION`
+ `PROFILE_FRAME`

### Capturing with RAD Telemetry

Consult the [RAD Telemetry] documentation for full details; the outline below covers the essentials.

**To capture with RAD Telemetry**

1. Establish the console variables that drive the RAD Telemetry capture, either through a configuration file or by typing them into the console while the game runs.

Every RAD Telemetry console variable is prefixed with `radtm_` — for instance `radtm_Address` and `radtm_Port` when your Telemetry server lives on a separate machine. Those variables are declared in `RADTelemetryModule.cpp`, and you are free to extend them to fit how you want to profile your title.

1. Start the RAD Telemetry server with either `telemetry.exe` or the standalone telemetry server.

1. Kick off a capture by issuing `radtm_ToggleEnabled`. You can also trigger it at launch by passing `+radtm_ToggleEnabled` on the command line.

1. End the session by running `radtm_ToggleEnabled` once more from the console or the remote console, or by terminating the game process. Because captures swell rapidly with the current instrumentation, it helps to keep them tight around the performance scenario you care about (ideally under 30 seconds).

1. Open your capture in the Telemetry visualizer (`telemetry.exe`) to study it.

## Scene Processing Gem

### Scene Processing Gem

The Scene Processing gem is where you set the defaults that govern how scene files — `.fbx` among them — get processed for your games. As one example, the FBX Settings tool lets you declare the file types and settings you want applied to your `.fbx` files. Asset Processor then runs them through so the results show up in the **Asset Browser**.

![[The Scene Processing gem enables Lumberyard to process scene files such for your game.]]

**Note**
This gem is mandatory and comes enabled by default in Lumberyard projects.

To learn how to work with file types and settings, see [Customize FBX asset export with FBX Settings](fbx-intro.md).

## Compressing Your Gem

### Compressing Your Gem

Packing a gem into a compressed bundle is how you make it shareable with other Lumberyard developers. The process is to zip up the gem directory's contents with whatever zip tool you favor, then swap the `.zip` filename extension for `.crate`. Keep the resulting `.crate` file below 4GB. Once you rename the `.zip` to `.crate`, anyone using your gem can install it simply by dragging and dropping it onto Lumberyard, which unpacks it for them.

**To compress your gem into a crate file**

1. With a file browser, navigate into the directory of your gem — for instance `lumberyard_version\dev\Gems\my_gem`.

1. Highlight everything inside that directory and zip it with your chosen zip tool.
**Note**
Leave the gem's own top-level folder out of the archive. Zip the files and folders that sit inside the *my_gem* directory, not the directory itself.
![[Compressing your directory to create a gem.]]

1. Once the `.zip` exists, strip off the `.zip` extension and give it a `.crate` one instead.

That completes your gem crate — it's now ready to hand out.

## Creating a Gem

### Creating a Gem

Wrapping your own assets in the Lumberyard gem format lets you build gems of your own. Doing so makes the package something you can distribute, reuse across projects, and toggle on or off easily as a developer.

What it comes down to is dropping your code, assets, and a handful of special files into the right directory layout. The procedure for that is laid out in detail across this chapter.

For how to organize your assets into a gem, refer to the following.

**Topics**
+ [Creating a New Empty Gem](gems-system-gems-creating-a-new-gem.md)
+ [Packaging Your Assets](gems-system-gems-packaging.md)
+ [Testing Your Gem](gems-system-gems-testing.md)
+ [Compressing Your Gem](gems-system-gems-compressing.md)

## Creating a New Empty Gem

### Creating a New Empty Gem

A brand-new, empty gem can be spun up either through the [Project Configurator](gems-system-gems-creating-a-new-gem-projconf.md) or from the [command line](gems-system-gems-creating-a-new-gem-cmdline.md). Either way, Lumberyard lays down a directory structure for the gem inside `\dev\Gems\` and drops in the special gem files and folders that a gem needs to operate.

**Topics**
+ [Creating a Gem with the Project Configurator](gems-system-gems-creating-a-new-gem-projconf.md)
+ [Creating a Gem from the Command Line](gems-system-gems-creating-a-new-gem-cmdline.md)

## Script Canvas Gem

### Script Canvas Gem

Turning on the Script Canvas gem switches on Lumberyard's visual scripting environment. Once it's active, the **Script Canvas** editor lets you build game logic without hand-writing any code.

![[Enable the Script Canvas gem for your game project to enable the Script Canvas editor.]]

For how to turn gems on, see [Enabling Gems](gems-system-using-project-configurator.md).

For more on building Script Canvas graphs, see [Creating Gameplay with Script Canvas](script-canvas-intro.md).

## Testing Your Gem

### Testing Your Gem

With your assets now sitting inside the gem's directory structure, you can switch the new gem on in your game project and put it to the test in Lumberyard.

**To enable and test your new gem**

1. Open the Project Configurator one of two ways:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Configure project**.
   + Launch the Lumberyard Project Configurator straight from `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. [Enable](gems-system-using-project-configurator.md) your new gem.

1. Close the **Project Configurator**.

1. Start Lumberyard and open a level.

1. Drop the gem's assets into your scene with the **Asset Browser** and confirm they look the way you intended. If they don't, double-check that the directories are set up correctly.

## Twitch v5 Gem

### Twitch v5 Gem

The **Twitch v5** Gem wraps the Legacy Twitch v5 RESTful API. Add this Gem to your Lumberyard project to reach the legacy [Twitch API v5] feature set.

**Warning**
Because Twitch API v5 is deprecated, you should consider [migrating] to the current Twitch API, which Lumberyard supports through the newer [Twitch API Gem](gem-twitch-api.md).

For guidance on bringing the Twitch v5 Gem into your Lumberyard project, see [Engaging Broadcasters and Viewers on Twitch](twitch-intro.md).

### Enable the Twitch v5 Gem

Switching the Twitch v5 Gem on goes like this:

1. Use [Project Configurator](configurator-projects.md) to add the **Twitch v5** Gem to your project. The **Twitch v5** Gem requires the following Gem as a dependency:
   + **HttpRequestor**

1. Configure your project. Use the following command.

```
   lmbr_waf configure
   ```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more on Gems, see the [Gems system documentation](gems-system-gems.md).

## User Login Default Gem

### User Login Default Gem

The UserLoginDefault Gem supplies a default, cross-platform user-login implementation that comes in handy for testing and debugging.

## Virtual Reality Gems

### Virtual Reality Gems

A range of Virtual Reality head-mounted displays (HMDs) is supported through the Oculus and OpenVR Virtual Reality gems.

For how to set up and use the Virtual Reality Gems, see [Configuring your Project for Virtual Reality](virtual-reality-configuring.md).

## Enabling Gems

### Enabling Gems

Gems get turned on either with the Project Configurator or from a command line. For the command-line route, see [Gems Commands](lmbr-exe-gem.md).

**To enable gems with the Project Configurator**

1. Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. For example, when using Visual Studio 2017 as your build platform, the Project Configurator is located at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. In the Project Configurator, pick your active game project and choose **Set as default**.

1. Click **Enable Gems**.
![[Image NOT FOUND]]

1. Tick the gems you want enabled.
![[Gems add assets and features to your game project in Lumberyard.]]

1. Click **Save**.

1. Should any of the gems you turned on be labeled **CODE & ASSETS**, you'll have to build the game project before those gems show up in Lumberyard Editor. If everything you enabled was labeled **ASSETS ONLY**, no build is needed before you open the project in Lumberyard Editor.

For more, see [Building Lumberyard projects](game-build-intro.md).
![[Gems that include codes and assets require building your game project. Build your game project using the lmbr_waf build command to enable gems.]]

## Twitch API Gem

### Twitch API Gem

The **Twitch API** Gem wraps the Twitch RESTful API. Add this Gem to your Lumberyard project to tap Twitch features by way of the [Twitch API]. It makes engaging broadcasters and reusing existing Twitch functionality in your game straightforward.

What the Twitch API Gem won't do is fetch the credentials you need to authenticate with the Twitch API — things like the User ID, Application/Client ID, or Bearer tokens. You have to feed that information to the Gem yourself through EBus calls. The kinds of Bearer tokens and how to obtain them are spelled out in the [Authentication] section of the Twitch developer documentation.

For guidance on bringing the Twitch API Gem into your Lumberyard project, see [Engaging Broadcasters and Viewers on Twitch](twitch-intro.md).

### Enable the Twitch API Gem

Switching the Twitch API Gem on goes like this:

1. Use [Project Configurator](configurator-projects.md) to add the **TwitchApi** Gem to your project. The **TwitchApi** Gem requires the following Gem as a dependency:
   + **HttpRequestor**

1. Configure your project. Use the following command.

```
   lmbr_waf configure
   ```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more on Gems, see the [Gems system documentation](gems-system-gems.md).
