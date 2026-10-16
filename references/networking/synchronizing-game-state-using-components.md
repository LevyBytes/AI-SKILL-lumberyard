# Synchronizing Game State Using Components

<a id="source-synchronizing-game-state-using-components"></a> <a id="source-synchronizing-game-state-using-components-1"></a> <a id="source-synchronizing-an-entity-with-a-netbindingcomponent"></a> <a id="source-binding-process-on-remote-nodes"></a> <a id="source-unbinding-process"></a> <a id="source-netbindable-component-flexibility"></a> <a id="source-entity-ids"></a>

Within the AZ framework, the network binding API gives components a means of keeping their states synchronized over the network.

Turning on network synchronization for a component takes the following:

1. Derive the component from `NetBindable` and put the network binding interfaces into effect.

1. Build a new replica chunk type, adding to it the datasets and RPCs needed to deliver synchronization.

**Topics**
+ [Synchronizing an Entity with a NetBindingComponent](synchronizing-game-state-using-components.md)
+ [Binding Process on Remote Nodes](synchronizing-game-state-using-components.md)
+ [Unbinding Process](synchronizing-game-state-using-components.md)
+ [NetBindable Component Flexibility](synchronizing-game-state-using-components.md)
+ [Entity IDs](synchronizing-game-state-using-components.md)
+ [Synchronizing Animations Across a Network](synchronizing-animations-across-a-network/adding-animation-synchronization-to-an-entity.md)
+ [Creating a NetBindable Component](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-binding.md)
+ [Transform Component Interpolation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-transform-component-interpolation.md)

### Synchronizing an Entity with a NetBindingComponent

Since a dedicated `NetBindingComponent` drives the actual binding work, any entity you want synchronized has to have a `NetBindingComponent` on it. When a game joins a multiplayer session, that `NetBindingComponent` gathers up the replica chunks from the entity's `NetBindable` instances and folds them into a [Replica](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica.md) primary. Spawning and other binding details for the entity are captured and stored by a dedicated `NetBindingChunk`. Any `NetBindingComponent` instance that activates during a multiplayer session begins the binding process on its own.

### Binding Process on Remote Nodes

When replicas reach remote nodes, `NetBindingChunk` launches the entity spawn and binding sequence on that remote node. This binding sequence is fully asynchronous. First the replicas come active. Next an entity spawn request goes into the queue. Once the entity is ready, its `NetBindable` components bind to the chunks that correspond to them. The entity is activated last.

### Unbinding Process

As replicas get removed, the affected `NetBindingComponent` instances begin the unbinding process. By default an entity unbound from a proxy replica is deleted, yet that need not always happen. A game is free to leave all its entities where they are and slide smoothly into single-player mode.

### NetBindable Component Flexibility

Binding an entity to the network requires a `NetBindingComponent` to be present. That arrangement lets `NetBindable` components serve in single-player modes at no extra runtime cost. You can also switch off `NetBindable` instances one at a time. This buys you extra flexibility: by default the transform component takes care of synchronizing an entity's transform, yet for special entities you can hand that job to a physics or animation component offering more advanced synchronization.

### Entity IDs

Within Lumberyard, a unique ID on every entity makes it referenceable inside the game. These entity IDs are 64-bit strings produced by an algorithm that guarantees uniqueness across computing devices. To keep binding simpler, the net binding system spawns the entities it binds to proxy replicas using the same ID as the primary.

In the diagram below you can see the net binding system both binding an entity onto the network and spawning one, with the spawned entity reusing the very ID that gets bound to a proxy replica.
