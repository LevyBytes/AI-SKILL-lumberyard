# Multiplayer Gem CVars: Server CVars

<a id="source-server-cvars"></a>

**gamelift_flexmatch_enable**
Tells the server process to turn on custom matchmaking backfill for FlexMatch.

**gamelift_flexmatch_onplayerremoved_enable**
Tells the server process to launch matchmaking backfill when a player is removed and an empty slot opens up.

**gamelift_flexmatch_start_delay**
A delay tacked onto the start of matchmaking backfill whenever a new game session is created.

**gm_netsec_enable**
Controls whether connections use network-level encryption. `0` turns encryption off, `1` turns it on. For the multiplayer gem the default is `0` (off).
Within the **Multiplayer Sample**, `game.cfg` flips this to enabled.


Prerequisites: [owning command, object or section context](overview.md).
