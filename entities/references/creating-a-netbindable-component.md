# Creating A Netbindable Component, Replica, Synchronizing Game State Using Scripts, Transform Component Interpolation

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Creating a NetBindable Component; Replica; Synchronizing Game State Using Scripts; Transform Component Interpolation.

## Creating a NetBindable Component

### Creating a NetBindable Component

Before a Lumberyard component can put data on the network, it has to carry the `NetBindingComponent`. That `NetBindingComponent` makes a [replica](network-replicas-replica.md) for the component and can bind whatever [replica chunk](network-replicas-chunks.md) a component produces to that replica.

**To enable networking on a component**

1. Have the component inherit from `AzFramework::NetBindable`:

```
   #include <AzFramework/Network/NetBindable.h>
   class ShipComponent
   : public Component
   , public AzFramework::NetBindable
   ```

1. Adjust the `AZ_COMPONENT` definition so it includes `AzFramework::NetBindable`:

```
   AZ_COMPONENT(ShipComponent,"{D466FD68-96C9-45AF-8A89-59402B0350F7}", AzFramework::NetBindable);
   ```

1. Adjust `SerializeContext` so it includes `AzFramework::NetBindable`:

```
   if (serialize)
   {
   serializeContext->Class<ShipComponent, AzFramework::NetBindable, AZ::Component>()
         ...
   }
   ```

1. Provide the `AzFramework::NetBindable` interfaces:

```
   // Called during network binding on the primary. Implementations should create and return a new binding.
   virtual GridMate::ReplicaChunkPtr GetNetworkBinding() = 0;

// Called during network binding on proxies.
   virtual void SetNetworkBinding(GridMate::ReplicaChunkPtr chunk) = 0;

// Called when network is unbound. Implementations should release their references to the binding.
   virtual void UnbindFromNetwork() = 0;
   ```

**Notes**
+ Leave the `AZ_COMPONENT` definition change out, and the `NetBindingComponent` won't recognize the component as it scans for components to add to the replica.
+ Omit the `SerializeContext` definition and the primary replica still works fine; the proxy, however, can't line up the IDs because it isn't serialized as an `AzFramework::NetBindable` interface.
+ Whenever you change these definitions, levels must be re-exported so the static IDs line up properly.

### Network Binding Function Details

The functions below are what you use to work with component entities over the network.

### GetNetworkBinding

A component calls this function to build its `ReplicaChunk` and set up whatever state it intends to keep synchronized across the session. Only the primary `ComponentEntity` calls it. Whatever `ReplicaChunk` it returns is automatically hooked up to the right `Replica`.

### SetNetworkBinding

This function hands a `ReplicaChunk` to the component and brings the component's internal data into line with that `ReplicaChunk`. It runs only on the proxy `ComponentEntity` instances already bound to an appropriate `Replica`.

### UnbindFromNetwork

Calling the `UnbindFromNetwork` function makes the component stop responding to data updates arriving from the network. This might happen, say, when the primary is gone, has been deactivated, or has handed control back to the local source.

### Creating a Chunk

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

### UnbindFromNetwork

```
void ShipComponent::UnbindFromNetwork()
{
    m_replicaChunk->SetHandler(nullptr);
    m_replicaChunk = nullptr;
}
```

### Maintaining State

Finally, put in checks so that any local edits to the preferred networkable state don't trample the networked state. You'll also need to refresh the replica chunk any time the local state changes while the component holds control of that state.

```
void ShipComponent::OnNewNetPlayerEntityId(const AZ::EntityId& playerEntityId, const GridMate::TimeContext& tc)
{
    (void)tc;
    SetPlayerEntityIdImpl(playerEntityId);
}

bool ShipComponent::SetFiringRPC(bool firing, const GridMate::RpcContext& rpcContext)
{
    if (AllowRPCContext(rpcContext))
    {
        SetFiring(firing);
    }

return false;
}

// Component implementation of to set firing
void ShipComponent::SetFiring(bool firing)
{
    m_isFiring = firing;

if (!AzFramework::NetQuery::IsEntityAuthoritative(GetEntityId()))
    {
        // If the ship component is not authoritative, send an RPC update to the replica chunk
        ShipComponentReplicaChunk* shipChunk = static_cast<ShipComponentReplicaChunk*>(m_replicaChunk.get());
        shipChunk->SetFiring(firing);
    }
    else
    {
        if (m_isFiring)
        {
            EBUS_EVENT_ID(GetGun(), ShipGunBus, StartFire);
        }
        else
        {
            EBUS_EVENT_ID(GetGun(), ShipGunBus, StopFire);
        }
    }
}

void ShipComponent::SetPlayerEntityIdImpl(AZ::EntityId playerEntityId)
{
    AZ_Error("ShipControllerComponent",!m_playerEntityId.IsValid() || !playerEntityId.IsValid(),"Trying to rebind an already bound ship");
    if (m_playerEntityId != playerEntityId)
    {
        m_playerEntityId = playerEntityId;
        HandleShipSetup();

if (m_replicaChunk && AzFramework::NetQuery::IsEntityAuthoritative(GetEntityId()))
        {
            // If you are authoritative over the entity and the component is replicated, update the value of the DataSet and propagate to clients
            ShipComponentReplicaChunk* shipChunk = static_cast<ShipComponentReplicaChunk*>(m_replicaChunk.get());
            shipChunk->m_playerEntityId.Set(m_playerEntityId);
        }
    }
}
```

## Replica

### Replica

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

### Replica ID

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

## Synchronizing Game State Using Scripts

### Synchronizing Game State Using Scripts

The Lua `ScriptComponent` lets you keep game state synchronized. Getting started with this through the Lua `ScriptComponent` resembles the process for any other component. It boils down to two main steps:

1. Add a `NetBindingComponent` to the definition of whatever entity holds the script and the `ScriptComponent` and whose state you intend to synchronize.

1. Within the script, every property that needs synchronizing has to be tagged for it. See [Network Binding Properties](lua-script-networking-binding.md) in the [Writing Lua Scripts](lua-scripting-intro.md) topic for more.

Finish those steps and your game state data ought to synchronize as intended.

## Transform Component Interpolation

### Transform Component Interpolation

When it's synchronized over the network, the **[Transform](component-transform.md)** component can locally interpolate its position and rotation values.

Interpolating transform values lets you smooth out how your entities move and turn when a server application is driving them. Lumberyard handles networking with replicas, which are either primary or proxy replicas. A primary replica is usually a server application controller that sets values directly. A proxy replica, generally living on a client application, takes regular updates from the primary replicas. Because network conditions shift, those updates can arrive late or at uneven intervals. In such cases interpolation lets your clients smooth the motion of entities controlled across the network, easing transform values toward the most recent values received until they line up.

Within Lumberyard Editor, the Entity Inspector is where you adjust these settings, found in the Transform component's **Network Sync** section.

To synchronize your entity across the network, the entity needs the Network Binding component and you have to switch on **Sync to replicas**. Without the network binding component, the interpolation mode settings do nothing.

Position interpolation and rotation interpolation can be handled independently.

**Position interpolation** means smoothing position across network updates and interruptions. It comes in handy when your objects shift location and you spot visual jitter or abrupt orientation changes caused by network conditions.

**Rotation interpolation** means smoothing rotation across network updates and interruptions. It comes in handy when your objects turn and you spot visual jitter or abrupt orientation changes caused by network conditions.

For either setting you have two choices: no interpolation whatsoever, which is the default, or linear interpolation. So if an object never moves and thus has no position to smooth over time, you can leave **Position interpolation** mode on **None**. If an object rotates and you spot visual jitter or abrupt position changes under poor network conditions, set **Rotation Interpolation** to **Linear**. That choice can yield smoother rotation change over time.

**Note**
The Transform component does not support scale interpolation.

### Network Optimization of the Transform Component

Network bandwidth is something the Transform component is tuned for. When your entity is synchronized over the network but only its position changes, just the new position values travel across the network. That sidesteps the network cost of shipping the whole transform. Rotation or scale of the transform behave the same way. It all happens automatically — no settings to change to take advantage of it.

To learn about supplying your own interpolation logic for the Transform component, see [Providing Your Own Interpolation Logic for the Transform Component](network-providing-custom-interpolation-logic.md).
