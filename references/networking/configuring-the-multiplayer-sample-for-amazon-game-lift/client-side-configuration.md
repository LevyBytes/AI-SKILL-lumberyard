# Configuring the Multiplayer Sample for Amazon GameLift: Client-Side Configuration

<a id="source-client-side-configuration"></a>

On the client end, the CVARs you have to configure are:

`sv_port`

`sv_map`

`gamelift_aws_access_key`

`gamelift_aws_secret_key`

`gamelift_fleet_id` or `gamelift_alias_id`

`gamelift_queue_name`

`gamelift_end_point`

`gamelift_playerid`

`gamelift_matchmaking_config_name`

These CVARs can be set from a console command or through the multiplayer sample user interface. For the full set of CVARs the Multiplayer Gem supports, see [Multiplayer Gem CVars](../multiplayer-gem-cvars/overview.md).

To configure the client side by way of CVARs, type the console command below.

```
+sv_port 33435 +gamelift_fleet_id <fleet> +gamelift_aws_access_key <aws access key> +gamelift_aws_secret_key <aws secret key>
```

**To use the multiplayer sample user interface to configure Amazon GameLift**

1. By default the multiplayer sample brings up the **Game Lobby** map. To add or change CVARs, choose **Amazon GameLift**.

1. Enter the GameLift configuration details and choose **Connect**.

1. To **create** a game session and join it automatically, pick the **Create Server** radio button and then:

1. Give the **Server Name** and the **Map** (`sv_map`) to load.

1. Provide the **Queue Name**, **Fleet ID**, or **Alias ID**.

1. Choose the **Create Server** button.

1. To **search** for and **join** a running game session, pick the **Join Server** radio button and then:

1. Give the **Queue Name**, **Fleet ID**, or **Alias ID**.

1. Choose **Refresh**. The active game sessions appear.

1. Pick a session and choose **Join**.

1. To lean on **matchmaking** to be slotted into a game session, pick the **FlexMatch** radio button and then:

1. Give the matchmaking **Config Name**.

1. Choose **Start Matchmaking**.


Prerequisites: [owning command, object or section context](server-side-configuration.md).
