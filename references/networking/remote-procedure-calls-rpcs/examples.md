# Remote Procedure Calls \(RPCs\): Remote Procedure Calls \(RPCs\), Remote Procedure Calls (RPCs), Examples, Example 1, Example 2, Example 3

<a id="source-remote-procedure-calls-rpcs"></a> <a id="source-remote-procedure-calls-rpcs-1"></a> <a id="source-examples-1"></a> <a id="source-example-1-1"></a> <a id="source-example-2-1"></a> <a id="source-example-3-1"></a>

RPCs give games a way to fire events or requests at remote nodes by way of replicas. You can use them to deliver a message to one particular node or to steer function calls toward the authoritative node. As an example, RPCs let you write functions that move an object, making sure those changes occur only on the node that owns it. In server-authoritative games, reliable RPCs work well for shipping frequent client input commands.

RPCs have these traits:
+ An RPC argument can be of any type, so long as a valid marshaler exists for it.
+ Every RPC request routes to the primary replica.
+ It's the primary replica's RPC handler function that decides whether to push the RPC out to the proxy replicas.
+ RPCs aren't retained in the history, so clients that join late may miss RPCs that were requested before they arrived.

As with datasets, you declare RPCs as members of a replica chunk. An RPC handler function gets bound to the RPC right in the declaration. When an RPC request comes in, it's passed along to the handler function together with the arguments and an `RpcContext` tied to that request.

Before it carries out the request, the RPC handler function can run extra checks.

An RPC's handler hands a Boolean value back to GridMate. On the replica's primary node, that value decides whether the RPC gets propagated out to all the proxies.

Remote procedure calls always run first on the replica's primary node, no matter whether a primary or a proxy made the original call. Based on the return value from the RPC handler, the primary node's handler then decides whether the RPC should reach the proxy nodes. Returning `true` means "propagate to all replica proxies," and `false` means "only invoke this RPC on the primary."

An RPC's constructor takes a string, which serves debugging and statistics purposes; any debugging or network monitoring surfaces that RPC name. With modern C++, you can also give the name inline, as the example below shows.

```
Rpc<RpcArg<AZ::u32>>::BindInterface<MyClass,
&MyClass::Func> Rpc = {"My RPC"};
```

### Examples

The examples that follow demonstrate using RPCs in GridMate.

### Example 1

In the example below, `Rpc1` is an RPC taking one parameter of type `u32`. It relies on the default `u32` marshaler.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc1Handler(AZ::u32 val, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<AZ::u32>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc1Handler> Rpc1;
};
```

### Example 2

In the example below, `Rpc2` is an RPC taking one parameter of type `s32`. It uses `IntegerQuantizationMarshaler`, spanning a range from `-100` to `100` and writing one byte to the wire.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc2Handler(AZ::s32 val, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<AZ::s32, GridMate::IntegerQuantizationMarshaler<-100, 100, 1>>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc2Handler> Rpc2;
};
```

### Example 3

In the example below, `Rpc3` is an RPC taking two parameters: a `u8` and a string. It uses the default marshaler for each argument.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc3Handler(AZ::u8 val, const AZStd::string& str, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<AZ::u8>, GridMate::RpcArg<const AZStd::string&>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc3Handler> Rpc3;
};
```
