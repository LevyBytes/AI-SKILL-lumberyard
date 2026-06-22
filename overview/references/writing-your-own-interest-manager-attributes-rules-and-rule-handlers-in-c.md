# Writing Your Own Interest Manager Attributes Rules And Rule Handlers In C, Marshalling, Configuring The Multiplayer Sample For Amazon Gamelift, Replicas ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C\+\+; Marshalling; Configuring the Multiplayer Sample for Amazon GameLift; Replicas; Replica Chunks.

## Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C\+\+

### Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C++

You're free to bolt your own logic onto GridMate's interest manager system. Building a custom rule handler means inheriting from and implementing the `GridMate::BaseRulesHandler` C++ interface. Here is the code for the `BaseRulesHandler` class.

```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\RulesHandler.h

namespace GridMate
{
    class InterestManager;

/**
    *  BaseRulesHandler: base handler class.
    *  RulesHandler's job is to provide InterestManager with matching pairs of attributes and rules.
    */
    class BaseRulesHandler
    {
    public:
        BaseRulesHandler()
            : m_slot(0)
        {}

virtual ~BaseRulesHandler() { };

/**
        *  Ticked by InterestManager to retrieve new matches or mismatches of interests.
        */
        virtual void Update() = 0;

/**
        *  Returns result of a previous update.
        *  This only returns changes that happened on the previous tick, not the whole world state.
        */
        virtual const InterestMatchResult& GetLastResult() = 0;

/**
        *  Called by InterestManager when the given handler instance is registered.
        */
        virtual void OnRulesHandlerRegistered(InterestManager* manager) = 0;

/**
        *  Called by InterestManager when the given handler is unregistered.
        */
        virtual void OnRulesHandlerUnregistered(InterestManager* manager) = 0;

/**
        *  Returns the InterestMananger that this handler is bound to, or nullptr if it's unbound.
        */
        virtual InterestManager* GetManager() = 0;

private:
        friend class InterestManager;

InterestHandlerSlot m_slot;
    };
} // namespace GridMate
```

The method worth noting is `GetLastResult`, whose return type is `InterestMatchResult`. At its core, `InterestMatchResult` is an unordered map tying each replica to the list of peers that ought to hold it. Should a peer be absent from a replica's list yet still hold the replica's proxy, the interest manager strips that proxy away. The declaration of the `InterestMatchResult` class appears below.

```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\InterestDefs.h

using InterestPeerSet = unordered_set<PeerId>;

/**
     * InterestMatchResult: a structure to gather new matches from handlers.
     * Passed to handler within matching context when handler's Match method is invoked.
     * User must fill the structure with changes that handler recalculated.
     *
     * Specifically, the changes should have all the replicas that had their list of associated peers modified.
     * Each entry replica - new full list of associated peers.
     */
    class InterestMatchResult : public unordered_map<ReplicaId, InterestPeerSet>
```

How your rule handler pairs up rules with attributes is entirely your call. So you have a place to begin, GridMate hands you a few basic base classes for rules and attributes, shown in the code below.

```
// dev\Code\Framework\GridMate\GridMate\Replica\Interest\InterestDefs.h

/**
    *  Base class for interest rules.
    */
    class InterestRule
    {
    public:
        explicit InterestRule(PeerId peerId, RuleNetworkId netId)
            : m_peerId(peerId)
            , m_netId(netId)
        {}

PeerId GetPeerId() const { return m_peerId; }
        RuleNetworkId GetNetworkId() const { return m_netId; }

protected:
        PeerId m_peerId; ///< the peer this rule is bound to
        RuleNetworkId m_netId; ///< network id
    };
    ///////////////////////////////////////////////////////////////////////////

/**
    *  Base class for interest attributes.
    */
    class InterestAttribute
    {
    public:
        explicit InterestAttribute(ReplicaId replicaId)
            : m_replicaId(replicaId)
        {}

ReplicaId GetReplicaId() const { return m_replicaId; }

protected:
        ReplicaId m_replicaId; ///< Replica id this attribute is bound to
    };
```

To dig deeper and find worked examples, look at the code for `GridMate::BitmaskInterestHandler` and `GridMate::ProximityInterestHandler`. Those source files live under the Lumberyard directory `dev\Code\Framework\GridMate\GridMate\Replica\Interest`.

## Marshalling

### Marshalling

You push data onto the network through `WriteBuffer`, and you pull incoming data back through `ReadBuffer`. Each buffer states the [endianness] it works with.

Whether the data belongs to a `DataSet` or an RPC, all of it gets marshalled through a specialization of the `Marshaler` type. A number of marshalers come predefined for the fundamental types (`int32`, `uint16`, `bool`, `float`, and so on), along with other common types such as containers and bitfields.

Marshalers and read/write buffers work hand in hand. A marshaler moves its data types into or out of the buffer. When the type is complex, such as a class or container, that marshaler hands each field off to nested marshalers. This nesting carries on until a fundamental type lands in the buffer using the network's endianness. You can write extra custom marshalers to handle your own types or to apply domain-specific compression. The default marshalers come from [template specialization].

GridMate's base `Marshaler` class is shown below.

```
namespace GridMate
{
    template<typename T>
    class Marshaler
    {
    public:
        void Marshal(WriteBuffer& wb, const T& value);
        void Unmarshal(T& value, ReadBuffer& rb);
    };
}
```

When you don't name a `Marshaler` instance on the data set or RPC declaration, the template specialization fills in.

You'll find the default marshaler for AZCore's `Vector3` math type implemented in `Code/Framework/GridMate/GridMate/Serialize/MathMarshal.h`:

```
namespace GridMate
{
    template<>
    class Marshaler<AZ::Vector3>
    {
    public:
        typedef AZ::Vector3 DataType;
        static const AZStd::size_t MarshalSize = sizeof(float) * 3;
        void Marshal(WriteBuffer& wb, const AZ::Vector3& vec) const
        {
            Marshaler<float> marshaler;
            marshaler.Marshal(wb, vec.GetX());
            marshaler.Marshal(wb, vec.GetY());
            marshaler.Marshal(wb, vec.GetZ());
        }
        void Unmarshal(AZ::Vector3& vec, ReadBuffer& rb) const
        {
            float x, y, z;
            Marshaler<float> marshaler;
            marshaler.Unmarshal(x, rb);
            marshaler.Unmarshal(y, rb);
            marshaler.Unmarshal(z, rb);
            vec.Set(x, y, z);
        }
    };
}
```

### Markers

Look back at how `MarshalSize` was declared above. `WriteBuffer` offers the notion of markers. A marker is a placeholder you can drop into the buffer so its value can be supplied once more data has been written after it. That comes in handy for putting a length field ahead of the data it describes. Because markers demand that whatever gets inserted has a fixed length, `MarshalSize` is queried to learn that length, which is why any marshaler that writes into a marker must declare a valid `MarshalSize`.

### Buffers

### Write Buffers

Three allocation schemes back write buffers:

**Dynamic** – Dynamically allocated and automatically grown

**Static** – Fixed size, allocated on the stack

**Static In Place** – Uses another buffer as its backing store

The `write` function defaults to the data type's default marshaler, but you're free to swap in a custom marshaler instead.

A type can be written to a network buffer in two ways:

1) The example that follows relies on the default marshaler for whatever type is handed to `Write()`. Here that's the float marshaler.

```
WriteBuffer wb;
wb.Write(1.0f);
```

2) This next example applies the `HalfMarshaler`, which halves the size of the float.

```
WriteBuffer wb;
wb.Write(1.0f, HalfMarshaler());
```

### Read Buffers

Read buffers come with built-in overflow detection and won't read any field once they've passed the end of the buffer. The `Read` method's return value lets you check for this. Keep in mind that when no data is read for a value, that value stays uninitialized.

### Predefined Marshalers

The marshalers GridMate predefines are as follows:

### Fundamental C++ Types

****

| **Floating point** | **Misc ** | **Unsigned ** | **Signed ** |
| --- | --- | --- | --- |
| `float` `double` | `char` `bool` `enum` (specify marshaled size by inheriting `enum` from a type) | `AZ::u8` `AZ::u16` `AZ::u32` `AZ::u64` | `AZ::s8` `AZ::s16` `AZ::s32` `AZ::s64` |

### Container Types

****

| **Sequence** | **Associative ** | **Explicit Marshalers ** |
| --- | --- | --- |
| `vector` `list` `string` | `map` `set` `unordered_map` `unordered_set` `multimap` `multiset` | `ContainerMarshaler` `MapContainerMarshaler` (Use these marshalers when the subtypes of the container require a non-default marshaler) |

### Utility Types

****

| **Name ** | **Description ** |
| --- | --- |
| ConversionMarshaler<SerializedType, OriginalType> | Casts statically between SerializedType (the on-the-wire type) and OriginalType (the type your code declares). |
| AZ::Crc32 | A CRC32 value. |
| AZStd::bitset | A class for arbitrary flags. |
| AZStd::pair | A std pair class. Used implicitly by the map, unordered_map, and multimap marshalers. |
| AZ::Aabb | An axis aligned bounding box. |
| AZStd::chrono::duration | A time duration in 32 bit milliseconds. |
| GridMate::UnionDataSet | A type safe tagged union designed for network transmission. |

### Compression Types

****

| **Name ** | **Description ** |
| --- | --- |
| Float16Marshaler | Compresses a float32 to float16. |
| HalfMarshaler | Compresses a float to half precision. |
| IntegerQuantizationMarshaler<Min, Max, Bytes> | Quantizes an integer in the range [Min, Max] to the number of bytes specified in Bytes. |

### Custom Marshalers

Rolling your own data marshaler just means specializing the `GridMate::Marshaler` type and supplying the expected `Marshal` and `Unmarshal` methods. When the data you write is a constant size, including the `MarshalSize` member lets the marshaler serve in places that require fixed sizes (markers, for instance).

### Fixed Size Custom Marshaler

Below is a sample of a fixed size custom marshaler.

```
namespace GridMate
{
    template<>
    class Marshaler<MyClass>
    {
    public:
        static const AZStd::size_t MarshalSize = sizeof(m_field1) + sizeof(m_field2);
        void Marshal(GridMate::WriteBuffer& wb, const MyClass& value) const
        {
            wb.Write(value.m_field1);
            wb.Write(value.m_field2);
        }
        void Unmarshal(MyClass& value, ReadBuffer& rb) const
        {
            rb.Read(value.m_field1);
            rb.Read(value.m_field2);
        }
    };
}
```

## Configuring the Multiplayer Sample for Amazon GameLift

### Configuring the Multiplayer Sample for Amazon GameLift

Getting the multiplayer sample ready for Amazon GameLift means working through the required setup on both the server and the client side.

### Server-Side Configuration

On the server end, override the `GridMate::OnSessionStarted()` handler. Inside it, sync the session state and load the matching map whenever the `sv_map` CVAR has been set, using the `Multiplayer::Utils::SynchronizeSessionState()` function.

Server-side configuration code appears in the following example.

```
void GameManager::OnSessionCreated(GridMate::GridSession* session)
{
     m_gameSession = session;
     if (m_gameSession)
     {
          if (m_gameSession->IsHost())
          {
               if (gEnv->IsDedicated())
               {
                    Multiplayer::Utils::SynchronizeSessionState(m_gameSession);
               }
          }
     }
}
```

Set these server CVARs however you need:

`gamelift_flexmatch_enable`

`gamelift_flexmatch_onplayerremoved_enable`

`gamelift_flexmatch_start_delay`

For more on these server CVARs that the Multiplayer Gem supplies, see [Server CVars](gems-system-gem-multiplayer-cvars.md#gems-system-gem-multiplayer-cvars-server).

### Client-Side Configuration

On the client end, the CVARs you have to configure are:

`sv_port`

`sv_map`

`gamelift_aws_access_key`

`gamelift_aws_secret_key`

`gamelift_fleet_id` or `gamelift_alias_id`

`gamelift_queue_name`

`gamelift_end_point`

`gamelift_playerid`

`gamelift_matchmaking_config_name`

These CVARs can be set from a console command or through the multiplayer sample user interface. For the full set of CVARs the Multiplayer Gem supports, see [Multiplayer Gem CVars](gems-system-gem-multiplayer-cvars.md).

To configure the client side by way of CVARs, type the console command below.

```
+sv_port 33435 +gamelift_fleet_id <fleet> +gamelift_aws_access_key <aws access key> +gamelift_aws_secret_key <aws secret key>
```

**To use the multiplayer sample user interface to configure Amazon GameLift**

1. By default the multiplayer sample brings up the **Game Lobby** map. To add or change CVARs, choose **Amazon GameLift**.

1. Enter the GameLift configuration details and choose **Connect**.

1. To **create** a game session and join it automatically, pick the **Create Server** radio button and then:

1. Give the **Server Name** and the **Map** (`sv_map`) to load.

1. Provide the **Queue Name**, **Fleet ID**, or **Alias ID**.

1. Choose the **Create Server** button.

1. To **search** for and **join** a running game session, pick the **Join Server** radio button and then:

1. Give the **Queue Name**, **Fleet ID**, or **Alias ID**.

1. Choose **Refresh**. The active game sessions appear.

1. Pick a session and choose **Join**.

1. To lean on **matchmaking** to be slotted into a game session, pick the **FlexMatch** radio button and then:

1. Give the matchmaking **Config Name**.

1. Choose **Start Matchmaking**.

### Create an Amazon GameLift Package

Building an Amazon GameLift package takes the following steps.

**To create a Amazon GameLift package**

1. Ahead of creating an Amazon GameLift package, do the following:
   + Compile game assets
   + Build the Lumberyard executable

1. Run the commands below to build the Amazon GameLift package:

```
   mkdir GameLiftPackageWindows
   ```

```
   cp -r MultiplayerSample_pc_Paks_Dedicated/* GameLiftPackageWindows/
   ```

```
   cp -r Bin64vc141.Dedicated/* GameLiftPackageWindows/
   ```

1. Copy the matching Visual Studio redistributable into the `GameLiftPackageWindows` folder.

1. Confirm the dedicated server launches from the `GameLiftPackageWindows` folder.

1. Upload the build and stand up a fleet from the Amazon GameLift console. For more information, see [Uploading Your Game to Amazon GameLift].

### Secured Connection (Not Amazon GameLift Specific)

To establish a secured connection, Amazon GameLift uses the OpenSSL-based secure socket driver. That secure socket driver can verify the client rather than the server, though.

To switch on a secured connection, edit the `game.cfg` file as follows:

```
gm_netsec_enable = 1
```

When client verification is wanted, edit the `game.cfg` file as follows:

```
gm_netsec_verify_client = 1
```

**Note**
By default, the certificate and private key load from the `multiplayersample.cert.pem` file (shared between the certificate and CA root) and from the `multiplayersample.key.pem` file. To point at different files, use the `gm_netsec_certificate` and `gm_netsec_private_key` CVARs.

## Replicas

### Replicas

To keep session state in sync, game sessions rely on replicas. Using one is a matter of declaring which states need synchronizing along with the remote procedure calls (RPCs) you support. Once you've bound the replica object to the network, the engine takes it from there, so you needn't fret over correctly routing messages or finding remote objects. The moment you add a local (primary) replica to the network, remote nodes discover it automatically, and matching remote proxy replica objects spring up on those nodes. Only the replica's owner may alter states, and fresh states propagate to every other node on their own. Any node can call an RPC, but each call is routed to the primary (owner) node for verification and handling.

**Topics**
+ [Replica](network-replicas-replica.md)
+ [Replica Chunks](network-replicas-chunks.md)
+ [Datasets](network-replicas-data-sets.md)
+ [Remote Procedure Calls (RPCs)](network-replicas-remote-procedure-calls.md)

## Replica Chunks

### Replica Chunks

A replica chunk is a network object you can extend yourself. A [replica](network-replicas-replica.md), which acts as both a container and a manager for replica chunks, can own one or more `ReplicaChunk` objects. A primary peer owns a replica, which then propagates to the other network nodes as a proxy replica. Generally, the data inside one replica chunk should hang together with the rest of the data it holds. Because a replica can carry several chunks, you can stash unrelated data in other chunks of that same replica.

A replica chunk may hold [Datasets](network-replicas-data-sets.md), [Remote Procedure Calls (RPCs)](network-replicas-remote-procedure-calls.md), or both. Datasets keep arbitrary data that only the primary replica can change, and any change spreads to the chunks in the proxy replicas across the other nodes. RPCs are methods you can run on remote nodes; they fire first on the primary, which then decides whether to push the call out to the proxies.

### Replica Chunk Requirements and Limitations

A replica chunk has a handful of key properties:
+ It supports up to 32 `DataSet` definitions.
+ It supports up to 256 RPC definitions.
+ Being reference counted, it has to be held with a [smart pointer].
+ It stays out of sync across the session until the replica manager is ready.

### Implementing a New Replica Chunk Type

There are two routes for implementing a new replica chunk type: deal with data set changes and RPC calls ("game logic") inside the chunk, or outside it. Either route shares these requirements:
+ Each chunk type's name has to be unique across the whole system. Every replica chunk type achieves this by implementing the static member function `const char* GetChunkName()`, whose returned string must uniquely pin down the chunk type.
+ To declare whether a given chunk type can change owners, every chunk type must override the `bool IsReplicaMigratable()` virtual function. When even one chunk in a replica isn't migratable, that replica's ownership can't move between peers.
+  Each chunk type has to define a smart pointer for holding instances of that chunk type.

### Declaring a Replica Chunk Type with Internal Game Logic Handling

If you want your replica chunk class to handle game logic on its own, derive it from `ReplicaChunk`:

```
class MyChunk : public GridMate::ReplicaChunk
{
public:
    GM_CLASS_ALLOCATOR(MyChunk); // Using GridMate's allocator

MyChunk()
        : m_data("Data", 0)                 // Initializing integer DataSet to zero, and assigning a name for it
        , MyRpcMethodRpc("MyRpcMethodRpc")  // Initializing RPC by passing in its name; the RPC name is for debugging purposes
    {
    }

typedef AZStd::intrusive_ptr<DataSetChunk> Ptr;          // Defining smart pointer type for this chunk
    static const char* GetChunkName() { return "MyChunk"; }  // Unique chunk type name
    bool IsReplicaMigratable() override { return false; }    // Specify whether the chunk can participate in replica's ownership changes

bool MyRpcMethod(int value, const GridMate::RpcContext& context)
    {
                     // Handle event here
        return true; // Propagate this call to all proxies
    }

GridMate::Rpc<GridMate::RpcArg<int>>::BindInterface<MyChunk, &CustomChunk::MyRpcMethod> MyRpcMethodRpc;
    GridMate::DataSet<int> m_data;
 };
```

### Declaring a Replica Chunk Type with External Game Logic Handling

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

Every replica chunk type you define needs to be registered with `ReplicaChunkDescriptorTable` so it can build the factory the [Replica Manager](network-replicas-replica-manager.md) needs.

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
