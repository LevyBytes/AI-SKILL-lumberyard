# Datasets, Task Manager, Remote Procedure Calls Rpcs, Replica Manager ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Datasets; Task Manager; Remote Procedure Calls \(RPCs\); Replica Manager; Sessions; Reacting to Session Events; Network Session Service Event Descriptions.

## Datasets

### Datasets

`DataSet` objects let you keep session state in sync over the network. The moment a value in the dataset changes, the updates go out automatically. A dataset can hold any type, provided that type supports the assignment and comparison operators. Your `DataSet` declaration may name a custom marshaler; leave one out and the `DataSet` object falls back on `GridMate::Marshaler<T>`.

A `DataSet` has to be declared within a `ReplicaChunk` object, and a single `ReplicaChunk` object can carry as many as 32 `DataSet` objects. You're required to give the dataset constructor a debug name.

The example below declares a `ReplicaChunk` object holding two `float` `DataSet` objects. One leans on the default marshaler; the other uses a custom marshaler named `MyCustomMarshaler`.

```
class MyChunkType : public GridMate::ReplicaChunk
{
    public:
    MyChunkType()
        : m_synchedFloat("SynchedFloat")
        , m_synchedHalf("SynchedHalf")
    {
    }

GridMate::DataSet<float> m_synchedFloat;
    GridMate::DataSet<float, MyCustomMarshaler> m_synchedHalf;
};
```

You can optionally tie a dataset to a callback on the chunk interface, so that the callback runs whenever fresh data shows up.

```
class MyChunkType : public GridMate::ReplicaChunk
{
public:
    MyChunkType()
        : m_synchedFloat("SynchedFloat")
    {
    }

// Callback to call when new data arrives.
    void OnSynchedFloatData(const float& newValue, const GridMate::TimeContext& timeContext);

GridMate::DataSet<float>::BindInterface<MyChunkType, amp;MyChunkType::OnSynchedFloatData> m_synchedFloat;
};
```

Datasets come with a guarantee of [Eventual consistency]. Ordinarily a dataset propagates unreliably. So that it can ride out possible packet losses while keeping latency down, GridMate sequences events like this:

1. A user alters a value in the dataset.

1. That fresh value gets broadcast out to the remote peers.

1. Changes to the dataset cease.

1. A grace period, whose length the user can configure, passes.

1. One final update is sent reliably.

1. Propagation pauses, to save bandwidth, until the next change comes.

You can adjust how long the grace period in step 4 lasts by calling `SetMaxIdleTime`:

```
...
GridMate::DataSet<Vector3> m_pos;
...

...
m_pos.SetMaxIdleTime(5.f);  // Suspend sending if m_pos has not changed for 5 ticks
...
```

### Carrier ACK Feedback

Carrier ACK feedback arrived as a preview feature in Lumberyard 1.12.

With the default GridMate behavior, one change to a dataset triggers four unreliable updates followed by a single reliable update. That can put a lot of reliable packets on the network. Since reliable packets need ordering, packets that come after a lost one can't be handled until the lost packet is resent successfully, and the resulting delay can produce jitter.

You can sidestep this by switching on carrier ACK feedback.

With carrier ACK feedback turned on, a changed dataset keeps pushing its update unreliably until the receiver returns an ACK confirming it got the update. That does away with the need to send updates reliably (step 5 from the previous section). On top of that, when a dataset update is acknowledged before the grace period set by `MaxIdleTime` runs out, GridMate skips sending the extra updates and saves bandwidth.

Turn on carrier ACK feedback by setting the `k_enableAck` property of `ReplicaTarget` to `true` in the `ReplicaTarget.cpp` file, like in the example below:

```
...
bool ReplicaTarget::k_enableAck = true;
...
```

### Examples

The examples here lay out three ways you can create datasets.

### Example 1

The example below makes a `DataSet` object that relies on the default marshaler to hold a `u32` value.

```
GridMate::DataSet<AZ::u32> m_data;
```

### Example 2

The example below makes a `DataSet` object that holds a float. Thanks to the marshaler named, the data written to the network is half-float in size.

```
GridMate::DataSet<float, HalfMarshaler> m_data;
```

### Example 3

The example below makes a `DataSet` object that holds an `s32` value using the default marshaler for `s32`. Each time the `DataSet` value changes, the `MyReplicaChunk` instance has its `DataSetHandler` function invoked. That holds on both primary and proxy nodes: the event fires on local data changes for the primary and on received data changes for the proxies.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    void DataSetHandler(const AZ::s32& value, const GridMate::TimeContext& context) { /* Data Changed Logic */ }
    GridMate::DataSet<AZ::s32>::BindInterface<MyReplicaChunk, &MyReplicaChunk::DataSetHandler> Data;
};
```

### Throttlers

An optional throttler parameter on the template lets you throttle datasets. The throttler gets to decide whether to send the data or hold back downstream updates until some condition is satisfied. A throttler has to implement the `WithinThreshold` method with the signature below.

```
bool WithinThreshold(T previousValue, T currentValue);
```

Whatever the method returns decides whether the data goes out to the proxy peers.

## Task Manager

### Task Manager

Two task manager instances live in the replica manager: one for updating and one for marshaling replicas. The updating tasks run during the replica manager's `UpdateFromReplica` step, while the marshaling tasks run during the `Marshal` step. A task may run other tasks as it executes. `TaskManager::Add` lines the tasks up in an ordered list, and `TaskManager::Wait` runs a task and blocks until it completes. Whenever an event fires in the replica system, replica manager drops the matching task into `TaskSystem`.

Here are a couple of examples of how this plays out:
+ A user changes a dataset's value inside a replica. That change has to be marshaled out to the other peers, so `OnReplicaChanged` is invoked on `ReplicaManager` and a `ReplicaMarshalTask` gets queued. Since replicas have to go out in creation order, the task's priority follows the replica's creation time. The queued task then runs at the right moment within the `Marshal` step.
+ A new proxy replica gets unmarshaled. When that happens, `OnReplicaUnmarshaled()` is invoked and a `ReplicaUpdateTask` is queued. Its priority is always zero, since the execution order doesn't matter here, and `UpdateFromReplica` is then called to let the user know about the new replica's data.

## Remote Procedure Calls \(RPCs\)

### Remote Procedure Calls (RPCs)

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

### Example 4

Should you want to pass a custom class as an RPC parameter, you first have to write a marshaler for it, as shown below.

```
struct MyClass
{
    AZ::Crc32 m_name;
    AZ::u32 m_value;
};

namespace GridMate
{
    template<>
    class Marshaler<MyClass>
    {
    public:
        static const AZStd::size_t MarshalSize = Marshaler<AZ::Crc32>::MarshalSize + sizeof(AZ::u32);

void Marshal(WriteBuffer& wb, const MyClass& value) const
        {
            wb.Write(value.m_name);
            wb.Write(value.m_value);
        }
        void Unmarshal(MyClass & value, ReadBuffer& rb) const
        {
            rb.Read(value.m_name);
            rb.Read(value.m_value);
        }
    };
}
```

You might declare an RPC that passes a parameter of that class like so:

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc4Handler(const MyClass& value, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<const MyClass&>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc4Handler> Rpc4;
};
```

In `Rpc4`, the lone argument is a `const` reference to a `MyClass` object. Specifying `const MyClass&` signals that the `Rpc4Handler` function accepts a `const` reference, which spares you copying the object as it's handed to the handler function. Under the hood, GridMate holds a temporary `MyClass` value, and that's what the reference points at; this temporary referent is cleaned up once the RPC has run. The same trick works for marshaling objects wrapped in smart pointers.

### Example 5

To invoke an RPC on a particular chunk instance, you just call the RPC, as the example below shows.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc5Handler(AZ::u32 val, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<AZ::u32>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc1Handler> Rpc5;
};

void Foo(MyChunkType* myChunkInstance)
{
    myChunkInstance->Rpc5(1);
}
```

`Rpc5` is an RPC that takes a single parameter of type `u32` and relies on the default `u32` marshaler. Calling `Foo` fires the RPC on the replica chunk instance, handing it a value of `1`.

### RPC Type Traits

RPCs accept an optional `typetraits` parameter. The `traits` class is expected to carry the traits below.

****

| Trait | Default Value | Description |
| --- | --- | --- |
| s_isReliable | true | Uses reliable transmission to send the RPC. |
| s_isPostAttached | true | Forces any dirty datasets to also be sent reliably in advance. This is useful if the RPC relies on the data in the datasets to be up to date on the destination peer. |

## Replica Manager

### Replica Manager

A subsystem known as the replica manager handles keeping replicas synchronized. Its responsibilities are:
+ Marshaling and unmarshaling the replicas in each peer
+ Forwarding replicas from one peer to another
+ Handling ownership changes of replicas
+ Managing replica lifetimes

**Managing Replica Lifecycle**
Here is what the replica manager is obligated to do:
+ Track every replica by retaining a reference-counted pointer to each primary and proxy replica object.
+ Preserve session-wide consistency by snapshotting and broadcasting a replica's final state before that replica is torn down.
+ Make sure all proxies arrive at eventual consistency before a replica gets deactivated.
+ Drop every GridMate reference to a replica object once that object has been destroyed.

**Topics**
+ [Binding a New Primary Replica to Replica Manager](#network-replicas-binding-new-primary-replica)
+ [Retrieving Replicas from Replica Manager](#network-replicas-retrieving-replicas-from-replica-manager)
+ [How Replica Manager Updates Replicas](#network-replicas-update)
+ [Task Manager](network-replicas-manager-task-manager.md)

### Binding a New Primary Replica to Replica Manager

Once you have created a new primary replica, bind it to the replica manager like this:

```
GridMate::ReplicaManager* replicaManager = session->GetReplicaMgr(); // Get replica manager from the current session
replicaManager->AddMaster(myReplica1); // Bind replica to replica manager
replicaManager->AddMaster(myReplica2); // Bind replica to replica manager
```

Their session's replica managers bind proxy replicas for you. Every `ReplicaManager` instance keeps a reference to each replica bound to it, and that only ends when the user invokes `Destroy()` on the replica or when the `ReplicaManager` itself goes away.

### Retrieving Replicas from Replica Manager

Each replica is tagged with a numeric identifier that is unique within the session. Locate a replica by its ID with `FindReplica(<ReplicaId>)`, as shown here:

```
GridMate::ReplicaPtr replica = replicaManager->FindReplica(<myReplicaId>);
AZ_Assert(replica != nullptr, "Replica with id=%d not found.", <myReplicaId>);
```

### How Replica Manager Updates Replicas

On an ongoing basis, the GridMate session prompts the replica manager to run replica updates. Those updates cover these actions:
+ Unmarshaling
+ Update from replica
+ Update replicas
+ Marshaling

### Marshaling: Sending Data to Other Peers

Any change to a replica has to reach every remote peer in the GridMate session. When a peer needs to relay one of its replica changes, that peer's replica manager turns the replica object into bytes inside a send buffer, then pushes it out onto the network. Marshaling a replica unfolds across two principal phases:
+ **Data Preparation** – A premarshaling step that decides, from the replica's changes, which RPCs and `DataSet` objects need to go out. It also confirms that the objects bound for transmission have intact data.
+ **Actual Marshaling** – Turning a replica object into a byte stream. How much data actually gets marshaled hinges on how much fresh information the primary replica carries compared with its matching remote proxy. A brand-new proxy replica, for example, needs the complete picture of the primary replica — its [datasets](network-replicas-data-sets.md), [RPCs](network-replicas-remote-procedure-calls.md), and construction metadata. A proxy replica that was already synchronized needs only what differs in the primary replica, plus any RPC calls still pending.

### Unmarshaling: Receiving Data from Other Peers

During unmarshaling, the replica manager talks with the remote peers, takes in and parses the new data they send, and brings its own replicas up to date as a result. That work might involve admitting new peers, spinning up new proxy replicas, processing ownership changes, or tearing down proxy replicas.

**Note**
See [Marshalling](network-marshalling.md) for additional detail on marshaling.

### Update from Replica: Updating Proxy Replicas

When a custom [ReplicaChunk](network-replicas-chunks.md) changes, an `UpdateFromChunk` callback fires that drives every proxy replica to refresh its state. This is also the stage where RPCs from both proxy and primary replicas get processed and invoked.

### Update Replicas: Updating Primary Replicas Locally

When a custom replica chunk changes, an `UpdateChunk` callback fires that drives every primary replica on a local peer to refresh its state.

## Sessions

### Sessions

Session connectivity and management come from the GridMate session service. It works with both hub-and-spoke (client/server) topologies and P2P full-mesh topologies.

A single GridMate instance can also run more than one session at once. Since each session brings up its own carrier and replica manager instances, sessions never interact with one another. When GridMate runs in P2P mode, its sessions support host migration.

**Topics**
+ [Starting and Stopping the Session Service](network-session-service-start-stop.md)
+ [Hosting a Session](network-session-service-hosting.md)
+ [Searching for a Session](network-session-service-searching.md)
+ [Joining a Session](network-session-service-joining.md)
+ [Reacting to Session Events](network-session-service-events.md)

## Reacting to Session Events

### Reacting to Session Events

A good deal of session behavior runs asynchronously, since a function can be invoked even though its result frequently isn't ready right away. Network transfer time, server-side processing, or the time a response takes can all delay messages, for example.

In Lumberyard, the [Working with the Event Bus (EBus) system](ebus-intro.md) acts as an event bus that can broadcast events once asynchronous session functions finish. The walkthrough here covers wiring your application to the event bus and handling connecting to and disconnecting from it.

### Setup

Have your application derive a class from `GridMate::SessionEventBus::Handler`. That class needs to include certain overridden session events, though you don't have to implement every one of them. Here's an example.

```
class MyClass : public GridMate::SessionEventBus::Handler
{
    public:
        void OnSessionJoined(GridMate::GridSession* session) override;
        void OnMemberJoined(GridMate::GridSession* session, GridMate::GridMember* member) override;
        void OnMemberLeaving(GridMate::GridSession* session, GridMate::GridMember* member) override;
};
```

### Connect

Here's how to hook up to the session event bus and begin receiving session events.

```
void MyClass::Init()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::SessionEventBus::Handler::BusConnect(gridMate);
    }
}
```

### Disconnect

Here's how to drop off the session event bus and stop receiving session events.

```
void MyClass::Term()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::SessionEventBus::Handler::BusDisconnect(gridMate);
    }
}
```

## Network Session Service Event Descriptions

### Network Session Service Event Descriptions

What each session event does is described below.

**`virtual void OnSessionServiceReady()`**
Fires once the session service is set to start handling sessions.

**`virtual void OnGridSearchStart(GridSearch* gridSearch)`**
Fires at the moment a grid search gets under way.

**`virtual void OnGridSearchComplete(GridSearch* gridSearch)`**
Lets the title know that a game search query has finished.

**`virtual void OnGridSearchRelease(GridSearch* gridSearch)`**
Fires when a grid search is released (deleted). After this event, holding onto the grid pointer is no longer safe.

**`virtual void OnMemberJoined(GridSession* session, GridMember* member)`**
Lets the title know that a fresh member has joined the game session.

**`virtual void OnMemberLeaving(GridSession* session, GridMember* member)`**
Lets the title know that a member is on the way out of the game session.
Once the callback returns, the member pointer is no longer valid.

**`virtual void OnMemberKicked(GridSession* session, GridMember* member)`**
Fires when a host chooses to kick a member. When that member actually leaves, an `OnMemberLeaving` event follows.

**`virtual void OnSessionCreated(GridSession* session)`**
Fires once a session has been created. From this callback onward, reaching session features is safe. As long as the client waits for the `OnSessionJoined` event, the host session is fully operational.

**`virtual void OnSessionJoined(GridSession* session)`**
Invoked on client machines to signal that the session was joined without error.

**`virtual void OnSessionDelete(GridSession* session)`**
Lets the title know that a session is about to be shut down.
Once the callback returns, the session pointer is no longer valid.

**`virtual void OnSessionError(GridSession* session, const string& errorMsg )`**
Invoked when a session error happens.

**`virtual void OnSessionStart(GridSession* session)`**
Invoked when the game (match) gets going.

**`virtual void OnSessionEnd(GridSession* session)`**
Invoked when the game (match) is over.

**`virtual void OnMigrationStart(GridSession* session)`**
Invoked when host migration kicks off.

**`virtual void OnMigrationElectHost(GridSession* session,GridMember*& newHost)`**
Invoked so the user can pick a member to become the new Host.
The value is disregarded if it is null, if it names the current host, or if the member's connection ID is invalid.

**`virtual void OnMigrationEnd(GridSession* session,GridMember* newHost)`**
Invoked once host migration has finished.

**`virtual void OnWriteStatistics(GridSession* session, GridMember* member, StatisticsData& data)`**
Invoked at the final chance to record statistics data for a session member.
