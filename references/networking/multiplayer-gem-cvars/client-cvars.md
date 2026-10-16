# Multiplayer Gem CVars: Client CVars

<a id="source-client-cvars"></a>

**mphost &lt;port number&gt;**
Spins up a `GridSession` on the local machine via the `LANSessionService`. The optional port number picks which port the grid session listens on.

**mpjoin &lt;server address&gt; &lt;port number&gt;**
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


Prerequisites: [owning command, object or section context](overview.md).
