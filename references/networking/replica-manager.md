# Replica Manager

<a id="source-replica-manager"></a> <a id="source-replica-manager-1"></a> <a id="source-binding-a-new-primary-replica-to-replica-manager"></a> <a id="source-retrieving-replicas-from-replica-manager"></a> <a id="source-how-replica-manager-updates-replicas"></a> <a id="source-marshaling-sending-data-to-other-peers"></a> <a id="source-unmarshaling-receiving-data-from-other-peers"></a> <a id="source-update-from-replica-updating-proxy-replicas"></a> <a id="source-update-replicas-updating-primary-replicas-locally"></a>

A subsystem known as the replica manager handles keeping replicas synchronized. Its responsibilities are:
+ Marshaling and unmarshaling the replicas in each peer
+ Forwarding replicas from one peer to another
+ Handling ownership changes of replicas
+ Managing replica lifetimes

**Managing Replica Lifecycle**
Here is what the replica manager is obligated to do:
+ Track every replica by retaining a reference-counted pointer to each primary and proxy replica object.
+ Preserve session-wide consistency by snapshotting and broadcasting a replica's final state before that replica is torn down.
+ Make sure all proxies arrive at eventual consistency before a replica gets deactivated.
+ Drop every GridMate reference to a replica object once that object has been destroyed.

**Topics**
+ [Binding a New Primary Replica to Replica Manager](replica-manager.md)
+ [Retrieving Replicas from Replica Manager](replica-manager.md)
+ [How Replica Manager Updates Replicas](replica-manager.md)
+ [Task Manager](task-manager.md)

### Binding a New Primary Replica to Replica Manager

Once you have created a new primary replica, bind it to the replica manager like this:

```
GridMate::ReplicaManager* replicaManager = session->GetReplicaMgr(); // Get replica manager from the current session
replicaManager->AddMaster(myReplica1); // Bind replica to replica manager
replicaManager->AddMaster(myReplica2); // Bind replica to replica manager
```

Their session's replica managers bind proxy replicas for you. Every `ReplicaManager` instance keeps a reference to each replica bound to it, and that only ends when the user invokes `Destroy()` on the replica or when the `ReplicaManager` itself goes away.

### Retrieving Replicas from Replica Manager

Each replica is tagged with a numeric identifier that is unique within the session. Locate a replica by its ID with `FindReplica(<ReplicaId>)`, as shown here:

```
GridMate::ReplicaPtr replica = replicaManager->FindReplica(<myReplicaId>); 
AZ_Assert(replica != nullptr, "Replica with id=%d not found.", <myReplicaId>);
```

### How Replica Manager Updates Replicas

On an ongoing basis, the GridMate session prompts the replica manager to run replica updates. Those updates cover these actions:
+ Unmarshaling
+ Update from replica
+ Update replicas
+ Marshaling

### Marshaling: Sending Data to Other Peers

Any change to a replica has to reach every remote peer in the GridMate session. When a peer needs to relay one of its replica changes, that peer's replica manager turns the replica object into bytes inside a send buffer, then pushes it out onto the network. Marshaling a replica unfolds across two principal phases:
+ **Data Preparation** – A premarshaling step that decides, from the replica's changes, which RPCs and `DataSet` objects need to go out. It also confirms that the objects bound for transmission have intact data.
+ **Actual Marshaling** – Turning a replica object into a byte stream. How much data actually gets marshaled hinges on how much fresh information the primary replica carries compared with its matching remote proxy. A brand-new proxy replica, for example, needs the complete picture of the primary replica — its [datasets](datasets/overview.md), [RPCs](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-remote-procedure-calls.md), and construction metadata. A proxy replica that was already synchronized needs only what differs in the primary replica, plus any RPC calls still pending.

### Unmarshaling: Receiving Data from Other Peers

During unmarshaling, the replica manager talks with the remote peers, takes in and parses the new data they send, and brings its own replicas up to date as a result. That work might involve admitting new peers, spinning up new proxy replicas, processing ownership changes, or tearing down proxy replicas.

**Note**
See [Marshalling](marshalling/markers.md) for additional detail on marshaling.

### Update from Replica: Updating Proxy Replicas

When a custom [ReplicaChunk](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-chunks.md) changes, an `UpdateFromChunk` callback fires that drives every proxy replica to refresh its state. This is also the stage where RPCs from both proxy and primary replicas get processed and invoked.

### Update Replicas: Updating Primary Replicas Locally

When a custom replica chunk changes, an `UpdateChunk` callback fires that drives every primary replica on a local peer to refresh its state.
