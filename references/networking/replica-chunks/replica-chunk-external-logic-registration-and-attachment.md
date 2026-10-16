# Replica Chunks: Declaring a Replica Chunk Type with External Game Logic Handling, Registering Chunk Type, Attaching a Replica Chunk to the Replica

<a id="source-declaring-a-replica-chunk-type-with-external-game-logic-handling"></a> <a id="source-registering-chunk-type"></a> <a id="source-attaching-a-replica-chunk-to-the-replica"></a>

If you'd rather your replica chunk class just ferry data and pass data changes and events along to a chosen handler (a separate class), derive your handler class from `ReplicaChunkInterface` and your replica chunk class from `ReplicaChunkBase`:

```
class CustomHandler : public GridMate::ReplicaChunkInterface
{
public:
    GM_CLASS_ALLOCATOR(CustomHandler); // using GridMate's allocator
 
    void DataSetHandler(const int& value, const GridMate::TimeContext& context)
    {
        // Handle changes
    }
 
    bool RpcHandler(AZ::u32 value, const GridMate::RpcContext &context)
    {
                     // Handle event here
        return true; // Propagate this call to all proxies
    }
};
  
class MyChunk : public GridMate::ReplicaChunkBase
{
public:
    GM_CLASS_ALLOCATOR(MyChunk); // Using GridMate's allocator
 
    MyChunk()
        : m_data("Data", 0)                // Initializing integer DataSet to zero and assigning a name for it
        , MyRpcMethodRpc("MyRpcMethodRpc") // Initializing RPC by passing its name; the RPC's name is used for debugging purposes
    {
    }
 
 
    typedef AZStd::intrusive_ptr<DataSetChunk> Ptr;         // Defining smart pointer type for this chunk
    static const char* GetChunkName() { return "MyChunk"; } // Unique chunk type name
    bool IsReplicaMigratable() override { return false; }   // Whether chunk can participate in replica's ownership changes
 
    GridMate::DataSet<int>::BindInterface<CustomHandler, &CustomHandler::DataSetHandler> m_data;
    GridMate::Rpc<GridMate::RpcArg<AZ::u32>>::BindInterface<CustomHandler, &CustomHandler::RpcHandler> MyRpcMethodRpcPC;
 };
```

### Registering Chunk Type

Every replica chunk type you define needs to be registered with `ReplicaChunkDescriptorTable` so it can build the factory the [Replica Manager](../replica-manager.md) needs.

Register replica chunks with this call:

```
GridMate::ReplicaChunkDescriptorTable::Get().RegisterChunkType<MyChunk>();
```

### Attaching a Replica Chunk to the Replica

A replica chunk has to be added to a replica before you bind that replica to replica manager. Once the replica is bound to replica manager, you can no longer add chunks to it or take chunks away.

Create a replica chunk with this call:

```
MyChunk::Ptr myChunk = GridMate::CreateReplicaChunk<MyChunk>(<...>);
```

Here `<...>` gets forwarded to the `MyChunk` constructor.

Attach the chunk to a replica with this call:

```
replica->AttachReplicaChunk(myChunk);
```

Or you can create and attach the chunk together in a single step:

```
GridMate::CreateAndAttachReplicaChunk<MyChunk>(replica, <...>);
```

Once the chunk is added to the replica, the replica keeps a smart pointer to it. The chunk isn't released until its replica is destroyed.

Prerequisites: [owning command, object or section context](replica-chunk-requirements-and-limitations.md).
