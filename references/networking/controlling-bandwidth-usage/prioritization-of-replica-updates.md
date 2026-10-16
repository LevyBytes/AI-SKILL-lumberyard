# Controlling Bandwidth Usage: Prioritization of Replica Updates, Tuning Bandwidth at Runtime

<a id="source-prioritization-of-replica-updates"></a> <a id="source-tuning-bandwidth-at-runtime"></a>

You can assign a priority to every [replica chunk](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-chunks.md). That priority is an integer running from `0` through `65534`, with larger numbers meaning higher priority. Higher-priority replicas go out first. The default is `32768`.

Prioritization carries the most weight alongside the bandwidth limiter, since it lets you mark which objects matter more and which matter less. Given a bandwidth cap and replicas you've prioritized well, the higher-priority objects get sent more frequently. Lower-priority objects only go out when there's bandwidth to spare.

As a convenience, GridMate ships five predefined priorities you can apply to custom replica chunks:

```
static const ReplicaPriority k_replicaPriorityHighest = 0xFFFE; // Decimal 65534, highest priority.

static const ReplicaPriority k_replicaPriorityHigh = 0xC000;    // Decimal 49152, high priority.

static const ReplicaPriority k_replicaPriorityNormal = 0x8000;  // Decimal 32768, normal priority. This is the Default.

static const ReplicaPriority k_replicaPriorityLow = 0x4000;     // Decimal 16384, low priority.

static const ReplicaPriority k_replicaPriorityLowest = 0x0000;  // Decimal 0, lowest possible priority.
```

Every chunk starts at normal priority (**`k_replicaPriorityNormal`**) by default. Use these predefined priorities directly, or build your own from them, as below:

```
// A replica chunk with this priority will be sent before all the chunks with Normal priority, but after all the chunks with High priority:
const ReplicaPriority k_myCustomPriority = (k_replicaPriorityNormal + k_replicaPriorityHigh) / 2; // (=Decimal 40960)
```

A whole replica's priority equals the highest priority among its chunks. You can set a chunk's priority once it's created or at any later point in its life, as below:

```
MyChunk::Ptr myChunk = GridMate::CreateReplicaChunk<MyChunk>(...);
myChunk->SetPriority(k_replicaPriorityLow); // Sets low priority for myChunk.
```

When chunks share a priority, they go out and arrive in creation order — replicas made earlier are sent and received first.

### Tuning Bandwidth at Runtime

While the game is live, you can tune bandwidth use through the following configuration variables (CVars):

****

| CVar | Description |
| --- | --- |
| gm_replicasSendTime | The time, in milliseconds, between replica transmissions. A value of 0 binds the interval to the GridMate tick rate. |
| gm_replicasSendLimit | The limit, in bytes, of the amount of replica data that can be sent per second. A value of 0 disables the limit. |
| gm_burstTimeLimit | The time, in seconds, that bursts in bandwidth are allowed. Bursts are allowed only if the bandwidth is not capped when the burst occurs. |


Prerequisites: [owning command, object or section context](controlling-the-send-rate.md).
