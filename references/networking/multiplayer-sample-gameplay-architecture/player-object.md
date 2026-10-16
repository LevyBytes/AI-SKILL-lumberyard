# Multiplayer Sample Gameplay Architecture: Player Object, Ship Object, See Also

<a id="source-player-object"></a> <a id="source-ship-object"></a> <a id="source-see-also"></a>

As each client joins the session, it builds an object on the server that stands in for the player and carries the information relevant to that player's configuration. Full control of player configuration stays with the client, and the server reads it from the object. The player object is made up of a `GamePlayerComponent` and an accompanying `GamePlayerChunk`.
+ `GamePlayerComponent` – Stands in for the player on the server. The client owns it while it replicates over to the server, and it handles per-client settings — the player's chosen name and the ship to spawn among them. A user is free to change those settings during play, with each change needing to propagate back to the server.
+ `GamePlayerChunk` – The [Replica Chunks](../replica/chunks.md) that holds player information on the server. The `GamePlayerChunk` names the player's display name and the ship the player wants to spawn.

### Ship Object

A `ShipComponent` plus a related `ShipComponentReplicaChunk` make up the ship object.
+ `ShipComponent` – Looks after the ship's overall logic, controls, and configurations.
+ `ShipComponentReplicaChunk` – Carries the RPCs that get invoked on the client and forwarded to the server, which then validates, sanitizes, and applies the outcome to the game state.

### See Also

For more on networking in the Multiplayer sample, see [Multiplayer Sample Network Features](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced-network-features.md).


Prerequisites: [owning section or bus context](principal-entities-in-the-multiplayer-sample.md).
