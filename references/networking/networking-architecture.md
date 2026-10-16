# Networking Architecture: Networking Architecture, Fundamental Concepts, GridMate Architecture

<a id="source-networking-architecture"></a> <a id="source-networking-architecture-1"></a> <a id="source-fundamental-concepts"></a> <a id="source-gridmate-architecture"></a>

Lumberyard ships a network layer that handles a broad range of game types across several operating systems without locking developers into any one network topology. Three topologies are open to you: P2P full mesh, client/server, and a hybrid that joins a full mesh network to a client/server network. Gameplay objects can be made either server authoritative or client authoritative.

In what follows, the terms peer and host carry these meanings:

**Peer** - Any network node taking part in a game session.

**Host** - A particular sort of peer, the one that runs the game session. It can sit on one of the game clients or live on a dedicated server.

The states of the various networked game objects stay in sync through GridMate's replication model. A key design element here is the idea of a `horizon`. Rather than holding a full graph of the replication network at every node, GridMate gives each node awareness only of the peers it connects to directly; everything past that is the "horizon." For routing alone, nodes track which replica updates arrive from which peer (upstream), so they know where to forward upstream requests and — for hub nodes — where to push them downstream. In short, a node that gets a request for a replica it doesn't own forwards it upstream.

### GridMate Architecture

The diagram below lays out GridMate's major components and how they relate.

Illustration: GridMate architecture ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/networking-architecture.md)).

For more, see the pages below.
+ [Carrier](gridmate-networking-and-lobby-setup.md)
+ [Marshalling](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-marshalling.md)
+ [Sessions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-session-service.md)
+ [Replicas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas.md)
+ [Replica Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica-manager.md)
