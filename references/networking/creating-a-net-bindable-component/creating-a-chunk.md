# Creating a NetBindable Component: Creating a Chunk, Example: Filling Out the AzFramework::NetBindable Interface, GetNetworkBinding, SetNetworkBinding

<a id="source-creating-a-chunk"></a> <a id="source-example-filling-out-the-azframeworknetbindable-interface"></a> <a id="source-getnetworkbinding-1"></a> <a id="source-setnetworkbinding-1"></a>

Once you've turned on the `NetBindable` interface for the *component*, you need to build a `ReplicaChunk` object to hold whatever state the component wants to share.

```
class ShipComponentReplicaChunk : public GridMate::ReplicaChunkBase
{
public:
    AZ_CLASS_ALLOCATOR(ShipComponentReplicaChunk, AZ::SystemAllocator, 0);

    static const char* GetChunkName() { return "ShipComponentReplicaChunk"; }

       ShipComponentReplicaChunk()
        : SetFiring("SetFireLaser")
        , m_playerEntityId("PlayerEntityId")
    {
    }

    bool IsReplicaMigratable()
    {
        return true;
    }

    GridMate::Rpc< GridMate::RpcArg<bool> >::BindInterface<ShipComponent, &ShipComponent::SetFiringRPC, NetworkUtils::ShipControllerRPCTraits> SetFiring;
    GridMate::DataSet<AZ::EntityId>::BindInterface<ShipComponent, &ShipComponent::OnNewNetPlayerEntityId> m_playerEntityId;
};
```

**Note**
 The component's `Reflect` function has to reflect this new replica chunk's datasets and RPCs.

```
AzFramework::NetworkContext* netContext = azrtti_cast<AzFramework::NetworkContext*>(context);

if (netContext)
{
    netContext->Class<ShipComponent>()
        ->Chunk<ShipComponentReplicaChunk>()
        ->RPC<ShipComponentReplicaChunk, ShipComponent>("SetFireLaser", &ShipComponentReplicaChunk::SetFiring)
        ->Field("PlayerEntityId", &ShipComponentReplicaChunk::m_playerEntityId)
        ;
}
```

For the component to respond when the `DataSet` object changes, one of these has to happen:
+ The replica chunk signals the component the moment the change occurs (in this example, that's handled through `DataSet`'s `BindInterface` extension).
+ The component polls the replica chunk and inspects the `DataSet` object for changes.

### Example: Filling Out the AzFramework::NetBindable Interface

The examples that follow show `GetNetworkBinding`, `SetNetworkBinding`, and `UnbindFromNetwork` in action.

### GetNetworkBinding

In the example below, the component spins up the new replica chunk and seeds the data to be networked. The primary replica calls this function to pull the binding out of the component.

```
GridMate::ReplicaChunkPtr ShipComponent::GetNetworkBinding()
{
    ShipComponentReplicaChunk* replicaChunk = GridMate::CreateReplicaChunk<ShipComponentReplicaChunk>();
    replicaChunk->SetHandler(this);
    m_replicaChunk = replicaChunk;

    return m_replicaChunk;
}
```

### SetNetworkBinding

In the example below, the component gets bound to the replica chunk it's given and gives up its local state in favor of the state the replica chunk specifies. Proxies call this function to pass their binding over to the component.

```
void ShipComponent::SetNetworkBinding(GridMate::ReplicaChunkPtr chunk)
{
    chunk->SetHandler(this);
    m_replicaChunk = chunk;

    ShipComponentReplicaChunk* shipControllerChunk = static_cast<ShipComponentReplicaChunk*>(m_replicaChunk.get());
    SetPlayerEntityIdImpl(shipControllerChunk->m_playerEntityId.Get());        
}
```


Prerequisites: [owning section or bus context](network-binding-function-details.md).
