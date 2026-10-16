# Creating a NetBindable Component

<a id="source-creating-a-netbindable-component-replica-synchronizing-game-state-using-scripts-transform-component-interpolation"></a> <a id="source-overview"></a> <a id="source-creating-a-netbindable-component"></a> <a id="source-creating-a-netbindable-component-1"></a> <a id="source-network-binding-function-details"></a> <a id="source-getnetworkbinding"></a> <a id="source-setnetworkbinding"></a> <a id="source-unbindfromnetwork"></a>

Before a Lumberyard component can put data on the network, it has to carry the `NetBindingComponent`. That `NetBindingComponent` makes a [replica](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica.md) for the component and can bind whatever [replica chunk](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-chunks.md) a component produces to that replica.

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
