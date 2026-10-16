# Controlling Bandwidth Usage

<a id="source-controlling-bandwidth-usage-using-bit-packing-in-lumberyard-networking-carrier-carrier-message-structure-"></a> <a id="source-overview"></a> <a id="source-controlling-bandwidth-usage"></a> <a id="source-controlling-bandwidth-usage-1"></a> <a id="source-controlling-the-send-rate"></a> <a id="source-bandwidth-limiter"></a> <a id="source-controlling-burst-length"></a>

[GridMate](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-intro.md) gives you several levers for managing how much bandwidth your game consumes, among them bandwidth throttling and prioritizing [replica](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica.md) updates.

### Controlling the Send Rate

A widely used way to cut bandwidth in multiplayer games is to govern the server send rate through GridMate. Picture a multiplayer game hosted on a dedicated server, with clients pushing their replica changes at the default rate — 60 frames per second, say. Dialing the server send rate down (to 20 transmissions per second, for example) trims bandwidth. For this to stay smooth, the client has to interpolate the game state it gets back from the server.

Govern the server send rate in GridMate by setting how often replica data goes out:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendTimeInterval(100); // Set the send interval to 100 milliseconds. 10 updates per second will be sent.
```

A `SetSendTimeInterval` of `0` ships data at the engine's frame rate. `0` is the default.

### Bandwidth Limiter

A second approach trades some replication latency for a cap on outgoing bandwidth. GridMate lets you do this by placing a bandwidth limit on the replica manager. Hand `SetSendLimit` a byte limit, as below:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendLimit(10000); // Set the transmission limit to 10 kilobytes per second.
```

A `SetSendLimit` of `0` turns the bandwidth limiter off. `0` is the default.

### Controlling Burst Length

The GridMate limiter can also make room for brief bandwidth bursts whenever your usage isn't already maxed out, which comes in handy across plenty of games. Take a multiplayer lobby: bandwidth use there is quite light. The moment the user joins the game, though, usage jumps as the initial game state replicates from server to client. Cap how long that burst may last by passing the number of seconds you want to `SetSendLimitBurstRange`, as below:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendLimitBurstRange(5.f); // Set the maximum permitted length of the burst to 5 seconds.
```

Bandwidth bursts are permitted for as many seconds as you specify, after which bandwidth gets capped at whatever `SetSendLimit` holds. `SetSendLimitBurstRange` defaults to 10 seconds. Should usage already sit at its limit when the burst hits, it stays capped and the `SetSendLimitBurstRange` value does nothing.
