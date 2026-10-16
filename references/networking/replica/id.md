# Replica: Replica ID, Lifetime, Sample Code

<a id="source-replica-id"></a> <a id="source-lifetime"></a> <a id="source-sample-code"></a>

Every replica carries its own unique ID, and that ID is guaranteed not to collide with any other within a single GridMate session. The replica ID lets you pull a replica back out of the session replica manager, as shown here:

```
GridMate::ReplicaManager* replicaManager = session->GetReplicaMgr();
GridMate::ReplicaPtr replica = replicaManager->FindReplica(myReplicaId);
 
if (replica == nullptr)
{
    // Replica with given ID does not exist
    return;
}
 
if (replica->IsProxy())
{
    // This is a proxy replica
}
 
if (replica->IsMaster())
{
    // This is a primary replica
}
```

### Lifetime

A `GridMate::ReplicaPtr` — a reference-counted smart pointer — governs how long a replica lives. Because the replica manager keeps a reference to each replica bound to it, your own code can safely drop its reference; the replica survives for as long as the replica manager still holds one. If you want to make the replica manager drop its reference and release the replica, call the method below:

```
replica->Destroy();
```

### Sample Code

In the sample below, a user-defined chunk gets built, a replica is created, the chunk is attached onto it, and the whole thing is bound into the session's replica manager.

```
// User-defined ReplicaChunk class to be carried with the replica
class MyChunk : public GridMate::ReplicaChunk
{
public:
    GM_CLASS_ALLOCATOR(MyChunk);
    typedef AZStd::intrusive_ptr<MyChunk> Ptr; // smartptr to hold the chunk
    static const char* GetChunkName() { return "MyChunk"; } // Unique chunk name
    bool IsReplicaMigratable() override { return false; } // Replica ownership
                                                          // cannot be changed
 
    MyChunk () : m_data("Data", 0) { } // chunk constructor
    void OnReplicaActivate(const ReplicaContext& rc) override // Called when replica is bound 
                                                              // to the replica manager (both
                                                              // on local and remote peers)
    {
        // printing out whether it is a proxy or a primary replica
        if (IsMaster())
            printf("I am primary!\n");
        if (IsProxy())
            printf("I am proxy!\n");
    }
 
    GridMate::DataSet<int> m_data; // data this chunk holds
 };
 
GridMate::ReplicaPtr replica = GridMate::Replica::CreateReplica(); // Creating a replica
GridMate::CreateAndAttachReplicaChunk<MyChunk>(replica); // Creating chunk of our custom type
                                                         // and attaching it to the replica
 
GridMate::ReplicaManager* replicaManager = session->GetReplicaMgr(); // Getting replica manager instance 
                                                                     // from current session
replicaManager->AddMaster(replica); // Binding replica to the replica manager, 
                                    // making local peer the owner of this replica
 
...
// Starting from this point and up until replica destruction, the replica and MyChunk object
// that the replica is carrying are synchronized with other peers.
// Other peers receive the new replica and bind it to their replica managers. When this is done, 
// OnReplicaActivate is triggered, and the "I am proxy" message is printed out on the remote peers. 
// Every change of m_data DataSet results in the synchronization of the new value in 
// the primary replica with all of the proxy replicas.
```


Prerequisites: [owning section or bus context](chunks.md).
