# Replica

<a id="source-replica"></a> <a id="source-replica-1"></a> <a id="source-replica-chunks"></a> <a id="source-limitations"></a> <a id="source-creating-a-replica-and-attaching-chunks"></a> <a id="source-binding-a-replica-to-the-session-replica-manager"></a> <a id="source-replica-ownership"></a> <a id="source-changing-ownership"></a>

A replica is one of the foundational pieces of GridMate's replication system, and network-connected GridMate peers are the parties that create them. As soon as a peer builds a replica, GridMate pushes that replica across the network so its state stays consistent for everyone in the session. The instance that a peer creates and holds locally is referred to as a *primary replica*, while the duplicate that other connected peers end up with is its *proxy replica*. Replica Manager takes care of instantiating replicas and keeping them in sync.

### Replica Chunks

Inside every replica sits a set of user-defined `ReplicaChunk` objects, and those objects stay synchronized with each peer participating in the session. Think of a replica chunk as a wrapper that bundles user-defined DataSet objects together with Remote Procedure Calls (RPCs). Whenever a `DataSet` object is modified, or an RPC fires, the replica synchronizes its state to the rest of the session.

### Limitations

The following constraints apply to replica chunks:
+  A single replica is capped at 32 chunks.
+  You can attach or detach chunks only while the replica remains unbound from any replica manager.

### Creating a Replica and Attaching Chunks

Build a replica by calling the method below:

```
GridMate::ReplicaPtr replica = GridMate::Replica::CreateReplica();
```

For the majority of scenarios a replica needs just a single chunk. When you want to both create a chunk and attach it to a replica in one shot, reach for the `CreateAndAttachReplicaChunk` helper, shown here:

```
GridMate::CreateAndAttachReplicaChunk<MyReplicaChunk>(replica, ...);
```

When all you need is to attach an existing chunk to a replica, do this:

```
replica->AttachReplicaChunk(myChunk);
```

Replica Chunks covers more about how replica chunks are created and propagated.

### Binding a Replica to the Session Replica Manager

A replica only synchronizes once it has been bound to the session replica manager. Having created the replica and attached its chunks, fetch the replica manager from the GridMate session, and then bind the replica to it like so:

```
GridMate::ReplicaManager* replicaManager = session->GetReplicaMgr();
replicaManager->AddMaster(replica);
```

Remote peers' replica managers spin up proxy replicas on their own, so those get bound automatically.

### Replica Ownership

The peer that creates a replica and binds it to the session replica manager becomes that replica's owner. Ownership is exclusive: just one peer owns any given replica. Only that owning peer holds authority to mutate the replica's state — for instance, editing the chunks' datasets or running its RPCs directly. State changes attempted on a proxy replica count as invalid and never propagate to the session. You can still call RPCs on a proxy replica, but those calls route to the owner for approval before running. Once approved, the RPC goes out to every proxy and also runs locally on the peer. Should the primary replica reject the call, none of the peers get the RPC.

### Changing Ownership

You can hand replica ownership from one peer to another, though the present owner has to consent to the handoff. Replica Chunks explains how a replica owner can block ownership from being transferred.

On a peer-to-peer network, ownership moves automatically whenever a session goes through host migration. You can also ask for it directly by calling the method below:

```
replica->RequestChangeOwnership(); // Request ownership of a given replica for the local peer
```

Transferring ownership runs asynchronously. The moment a transfer wraps up, the `OnReplicaChangeOwnership` callback informs each replica chunk of the change.
