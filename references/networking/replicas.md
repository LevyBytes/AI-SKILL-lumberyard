# Replicas: Replicas

<a id="source-replicas"></a> <a id="source-replicas-1"></a>

To keep session state in sync, game sessions rely on replicas. Using one is a matter of declaring which states need synchronizing along with the remote procedure calls (RPCs) you support. Once you've bound the replica object to the network, the engine takes it from there, so you needn't fret over correctly routing messages or finding remote objects. The moment you add a local (primary) replica to the network, remote nodes discover it automatically, and matching remote proxy replica objects spring up on those nodes. Only the replica's owner may alter states, and fresh states propagate to every other node on their own. Any node can call an RPC, but each call is routed to the primary (owner) node for verification and handling.

**Topics**
+ [Replica](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica.md)
+ [Replica Chunks](replica-chunks/replica-chunk-requirements-and-limitations.md)
+ [Datasets](datasets/overview.md)
+ [Remote Procedure Calls (RPCs)](remote-procedure-calls-rpcs/examples.md)
