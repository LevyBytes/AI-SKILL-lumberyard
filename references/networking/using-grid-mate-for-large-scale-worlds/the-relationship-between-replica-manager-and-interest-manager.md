# Using GridMate for Large\-Scale Worlds

<a id="source-using-gridmate-for-large-scale-worlds"></a> <a id="source-using-gridmate-for-large-scale-worlds-1"></a> <a id="source-the-relationship-between-replica-manager-and-interest-manager"></a> <a id="source-interest-manager"></a> <a id="source-slice-caching-and-entity-lifecycle-management"></a> <a id="source-multiplayer-sample-implementation"></a>

Networking in Lumberyard runs on GridMate. For networked worlds at large scale, Lumberyard answers with the interest manager.

**Topics**
+ [The Relationship Between Replica Manager and Interest Manager](the-relationship-between-replica-manager-and-interest-manager.md)
+ [Interest Manager](the-relationship-between-replica-manager-and-interest-manager.md)
+ [Slice Caching and Entity Lifecycle Management](the-relationship-between-replica-manager-and-interest-manager.md)
+ [Multiplayer Sample Implementation](the-relationship-between-replica-manager-and-interest-manager.md)
+ [Proximity Net Interest Component](game-player-net-interest.md)
+ [Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C++](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-interest-manager-custom-rule-handler.md)

### The Relationship Between Replica Manager and Interest Manager

The interest manager is an optional layer that governs how replicas get sent in large-scale networked games. [Replica Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica-manager.md) runs perfectly well on its own, but on its own it pushes replicas out to every peer, so every associated entity carrying a Network Binding component turns up on every peer. Once you create and initialize the Interest Manager component, it instructs the replica manager to stop blanket-broadcasting all replicas to all peers. The interest manager effectively supervises the replica manager and orchestrates which replicas go to which peers.

### Interest Manager

Pushing every replica to every peer simply doesn't scale to large networked worlds. In those cases, the interest manager lets you decide which replicas reach which peers and under which circumstances. How interest manager, clients, and replicas relate is shown in the diagram below.

Under this setup, replicas carry *attributes*. A peer can hold *rules* spelling out when an attribute matches and gets delivered to or pulled from that peer. On your server or authoritative peer you can run a handful of *rule handlers* that pair rules with attributes. Matching, merging the results, and then sending or removing replicas from the right peers is all handled by the interest manager.

Imagine you'd like a spatial system that replicates objects according to where your client peer sits in the world. Here an *attribute* would be a geometric volume capturing the replica's position and extent. A *rule* would describe a geometric volume your client treats as its zone of interest. And a *rule handler* would carry out the clever spatial matching between those volumes.

Down at the implementation level, GridMate builds attributes, rules, and handlers from these constructs:

```
GridMate::ProximityInterestAttribute
GridMate::ProximityInterestRule
GridMate::ProximityInterestHandler
```

A working version of all this ships inside the [Multiplayer Sample](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced.md) bundled with Lumberyard. If you want the full account of authoring your own attributes, rules, and rule handlers, see [Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C++](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-interest-manager-custom-rule-handler.md).

### Slice Caching and Entity Lifecycle Management

For the interest manager, `NetBindingSystem` caches slices. Slice instances get cached and then reused across entities drawn from the same slice instance. Each time a replica is activated, the cache is consulted to learn whether a slice holding the entity already sits there. On a hit, that existing entity gets reused.

Once a game entity is no longer wanted (in other words, `UnBindGameEntity` is invoked), it falls to `NetBindingSystem` to either deactivate or destroy the entity. An entity found in the cache is deactivated by `NetBindingSystem`; one that isn't in the cache is destroyed.

### Multiplayer Sample Implementation

You can see how to perform interest-based filtering of networked entities in your own project by looking at the Multiplayer sample.

Since the point is to govern entities, the interest manager has to operate on entities and components. To pull this off, the Multiplayer sample relies on these components:
+ Interest Manager
+ Game Player Net Interest
+ Proximity Net Interest

The sample isn't exhaustive, but it gives you a foothold for grasping the technology and building a system suited to your own requirements.
