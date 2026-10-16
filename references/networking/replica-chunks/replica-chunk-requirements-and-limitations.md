# Replica Chunks

<a id="source-replica-chunks"></a> <a id="source-replica-chunks-1"></a> <a id="source-replica-chunk-requirements-and-limitations"></a> <a id="source-implementing-a-new-replica-chunk-type"></a> <a id="source-declaring-a-replica-chunk-type-with-internal-game-logic-handling"></a>

A replica chunk is a network object you can extend yourself. A [replica](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica.md), which acts as both a container and a manager for replica chunks, can own one or more `ReplicaChunk` objects. A primary peer owns a replica, which then propagates to the other network nodes as a proxy replica. Generally, the data inside one replica chunk should hang together with the rest of the data it holds. Because a replica can carry several chunks, you can stash unrelated data in other chunks of that same replica.

A replica chunk may hold [Datasets](../datasets/overview.md), [Remote Procedure Calls (RPCs)](../remote-procedure-calls-rpcs/examples.md), or both. Datasets keep arbitrary data that only the primary replica can change, and any change spreads to the chunks in the proxy replicas across the other nodes. RPCs are methods you can run on remote nodes; they fire first on the primary, which then decides whether to push the call out to the proxies.

### Replica Chunk Requirements and Limitations

A replica chunk has a handful of key properties:
+ It supports up to 32 `DataSet` definitions.
+ It supports up to 256 RPC definitions.
+ Being reference counted, it has to be held with a [smart pointer].
+ It stays out of sync across the session until the replica manager is ready.

### Implementing a New Replica Chunk Type

There are two routes for implementing a new replica chunk type: deal with data set changes and RPC calls ("game logic") inside the chunk, or outside it. Either route shares these requirements:
+ Each chunk type's name has to be unique across the whole system. Every replica chunk type achieves this by implementing the static member function `const char* GetChunkName()`, whose returned string must uniquely pin down the chunk type.
+ To declare whether a given chunk type can change owners, every chunk type must override the `bool IsReplicaMigratable()` virtual function. When even one chunk in a replica isn't migratable, that replica's ownership can't move between peers.
+  Each chunk type has to define a smart pointer for holding instances of that chunk type.

### Declaring a Replica Chunk Type with Internal Game Logic Handling

If you want your replica chunk class to handle game logic on its own, derive it from `ReplicaChunk`:

```
class MyChunk : public GridMate::ReplicaChunk
{
public:
    GM_CLASS_ALLOCATOR(MyChunk); // Using GridMate's allocator
 
    MyChunk() 
        : m_data("Data", 0)                 // Initializing integer DataSet to zero, and assigning a name for it
        , MyRpcMethodRpc("MyRpcMethodRpc")  // Initializing RPC by passing in its name; the RPC name is for debugging purposes
    {
    }
 
 
    typedef AZStd::intrusive_ptr<DataSetChunk> Ptr;          // Defining smart pointer type for this chunk
    static const char* GetChunkName() { return "MyChunk"; }  // Unique chunk type name
    bool IsReplicaMigratable() override { return false; }    // Specify whether the chunk can participate in replica's ownership changes
  
    bool MyRpcMethod(int value, const GridMate::RpcContext& context)
    {
                     // Handle event here
        return true; // Propagate this call to all proxies
    }
  
    GridMate::Rpc<GridMate::RpcArg<int>>::BindInterface<MyChunk, &CustomChunk::MyRpcMethod> MyRpcMethodRpc;
    GridMate::DataSet<int> m_data;
 };
```
