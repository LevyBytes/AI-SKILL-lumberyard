# Overview, Using Gridmate For Large Scale Worlds, Using Lumberyard Networking, Setting Up A Lobby

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Overview; Using GridMate for Large\-Scale Worlds; Using Lumberyard Networking; Setting up a Lobby.

## Overview

### Overview

Multiplayer support in Lumberyard is delivered through this stack of software layers:
+ AZFramework
  + Netbinding
+ GridMate
  + Replica
  + Session
  + Carrier
  + Driver

A diagram further down depicts how these layers fit together.

### NetBinding

AzFramework's network binding API gives components a means to keep their state in sync across the network. Underneath, the API sits on top of GridMate replicas. The actual binding work is handled by a dedicated `NetBindingComponent`, which means any entity you want synchronized has to carry a `NetBindingComponent`. Once a game joins a multiplayer session, that `NetBindingComponent` gathers replica chunks from the entity's `NetBindables` and attaches them to a replica primary.

### GridMate

GridMate is a library that lets you add online capabilities to your games across a range of operating systems and devices without much effort. Its API breaks into two broad areas: network synchronization and online systems. Every API was built to be modular and extensible. You can turn services on independently, and each API can be backed by a different implementation. For easy customization, optional capabilities ship as plugins. GridMate sits on top of Lumberyard's AzCore library. To keep things modular and extensible, the service APIs rely on EBuses (AzCore's take on signals and slots). Two specific allocators handle all GridMate allocations: network-synchronization-API allocations flow through `GridMateAllocatorMP`, while `GridMateAllocator` covers everything else, including the online APIs and core system allocations. Debugging is also supported by way of AzCore's Driller framework. Every network and replication event gets reported and can be captured so you can log and debug.

### Replica

A single-primary replication model is what GridMate uses. Per replica, exactly one node in the session holds the primary copy and the rest hold a proxy. Any replica can be moved between nodes individually at any moment.

The replica sits at the heart of GridMate's replication model. Together with their chunks, datasets, and RPCs, replicas give you a way to capture game state and push it out. They are also where external game systems plug in. Ownership of a replica can rest with any node on the network, and a replica can be migrated to whatever node handles it most efficiently.

A local copy of the replica manager runs on every node in the replication network. Whenever a node forms a connection to another node, it registers that node with the replica manager as a peer, gradually constructing its replication network.

A notable part of GridMate replica design is that the system broadcasts. Plenty of replication systems let you name replication targets outright, whether per replica or per update. That bid to squeeze out bandwidth savings tends to be fragile and shifts the load onto gameplay programmers, who usually know less about network desynchronization. GridMate instead operates on the principle that "when something happens, it happens for everyone".

### Session

Keeping up the connectivity needed between members of a game session is the job of the session service. GridMate's session service pairs a lightweight matchmaking API, so you can plug into existing matchmaking services, with a session implementation that handles a trio of layouts: P2P full mesh, client/server, plus a hybrid that joins a full mesh network to a client/server network. Full mesh topology is what enables host migration. Migrating the host is a multi-step affair that kicks off as nodes lose their link to the session host. Host election comes first: as nodes drop the host, they broadcast a request to elect a fresh host and run through a sequence of voting rounds until either a majority forms or the election times out. From there, the new host(s) begin migrating, severing troublesome connections and moving replicas around until the session settles down enough to resume normal operation. The connection graph can get quite shaky during this window, so several measures are applied to raise the odds of success.

### Carrier

Both reliable and unreliable messaging are offered by GridMate's carrier implementation. A channel carries the messages, with each channel standing for its own independent message stream. The same channel can carry both reliable and unreliable messages. Inside a channel, messages always arrive in order, and any unreliable message that shows up out of order is simply dropped. To limit how far packet loss and reordering spread, GridMate allows for several channels, and it dedicates separate channels to replication traffic and voice chat. So the game thread isn't disrupted, the present carrier implementation runs its network sends and receives on a separate IO thread. Splitting sends and receives across their own threads and folding in epoll/IOCP is on the roadmap. For congestion control, connection handshakes, and network simulators, the carrier API exposes hooks. You may rely on GridMate's defaults or swap in implementations of your own.

### Driver

At the bottom of the transport layer, the driver is the interface. Several driver implementations come with Lumberyard: `SocketDriver` is a general-purpose socket driver covering BSD/WinSock/Posix sockets on their respective operating systems, while `SecureSocketDriver` provides encrypted communication over the DTLS protocol via OpenSSL.

### Other GridMate Features

GridMate also includes the following:
+ **Online Service** - Supplies the core user information the other APIs depend on.
+ **Achievements** - An API that backs in-game achievements.
+ **Leaderboards** - An API that backs leaderboards.
+ **Online Storage** - An API that backs online storage.

### CryNetwork Backward Compatibility (Deprecated)

For the retired legacy "CryNetwork" networking system, Lumberyard keeps a backwards compatibility layer. That layer lives mostly inside the CryNetwork library and is surfaced through the `INetwork` interface. Its purpose is narrow: it exists only so that projects originally built on CryNetwork can be moved over to Lumberyard's networking technology (NetBinding components plus GridMate). Since this compatibility API uses CPU and bandwidth poorly, we strongly advise against building or shipping multiplayer games on it.

For details about the compatibility layer, see [CryNetwork Backward Compatibility].

**Topics**
+ [NetBinding](#networking-overview-netbinding)
+ [GridMate](#networking-overview-gridmate)
+ [Other GridMate Features](#networking-overview-other-features)
+ [CryNetwork Backward Compatibility (Deprecated)](#networking-overview-crynetwork-shim)
+ [Networking Architecture](networking-architecture.md)
+ [Carrier](network-carrier.md)
+ [Marshalling](network-marshalling.md)
+ [Sessions](network-session-service.md)
+ [Replicas](network-replicas.md)
+ [Replica Manager](network-replicas-replica-manager.md)

## Using GridMate for Large\-Scale Worlds

### Using GridMate for Large-Scale Worlds

Networking in Lumberyard runs on GridMate. For networked worlds at large scale, Lumberyard answers with the interest manager.

**Topics**
+ [The Relationship Between Replica Manager and Interest Manager](#network-interest-manager-large-scale-worlds-replica-manager-and-interest-manager)
+ [Interest Manager](#network-interest-manager-large-scale-worlds-interest-manager)
+ [Slice Caching and Entity Lifecycle Management](#network-interest-manager-large-scale-worlds-caching)
+ [Multiplayer Sample Implementation](#network-interest-manager-large-scale-worlds-multiplayer-sample-implementation)
+ [Proximity Net Interest Component](#network-interest-manager-large-scale-worlds-proximity-net-interest-component)
+ [Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C++](network-interest-manager-custom-rule-handler.md)

### The Relationship Between Replica Manager and Interest Manager

The interest manager is an optional layer that governs how replicas get sent in large-scale networked games. [Replica Manager](network-replicas-replica-manager.md) runs perfectly well on its own, but on its own it pushes replicas out to every peer, so every associated entity carrying a Network Binding component turns up on every peer. Once you create and initialize the Interest Manager component, it instructs the replica manager to stop blanket-broadcasting all replicas to all peers. The interest manager effectively supervises the replica manager and orchestrates which replicas go to which peers.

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

A working version of all this ships inside the [Multiplayer Sample](sample-project-multiplayer-enhanced.md) bundled with Lumberyard. If you want the full account of authoring your own attributes, rules, and rule handlers, see [Writing Your Own Interest Manager Attributes, Rules and Rule Handlers in C++](network-interest-manager-custom-rule-handler.md).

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

### Interest Manager Component

Lumberyard's `AzFramework::InterestManagerComponent` is meant to serve as a system component within your application.

When it runs, the `InterestManagerComponent` brings up both the interest manager and these built-in rule handlers:
+ Proximity rule handler (`GridMate::ProximityInterestHandler`) – Reach for the proximity rule handler when you want each peer's visible entities decided by spatial proximity. Axis-aligned bounding boxes drive this handler.
+ Bitmask rule handler (`GridMate::BitmaskInterestHandler`) – Reach for the bitmask rule handler when you want replicas filtered out according to a bit mask value, which suits entities whose visibility comes down to custom grouping.

You register `InterestManagerComponent` as a system component by overriding `AZ:: Module:: GetRequiredSystemComponents()`. Being a system component, the `InterestManagerComponent` comes up ahead of any nonsystem entities and nonsystem components. For further detail, see [System Components](az-module-system-components.md).

The code below is provided for reference; its source file is `\dev\MultiplayerSample\Gem\Code\Source\MultiplayerSampleModule.cpp`.

```
class MultiplayerSample
    : public CryHooksModule
{
    public:
        MultiplayerSample()
            : CryHooksModule()
        {
            ...
            // System Components
            RegisterSystemComponent<AzFramework::InterestManagerComponent>(); // enabling interest management
			...
        }
		template<class T>
        void RegisterSystemComponent()
        {
            m_descriptors.push_back(T::CreateDescriptor());
            m_systemComponents.push_back(azrtti_typeid<T>());
        }
        /**
         * Add required SystemComponents to the SystemEntity.
         */
        AZ::ComponentTypeList GetRequiredSystemComponents() const
        {
            return m_systemComponents; // this is how Lumberyard will get your system components and attach them on your behalf
        }
		...
        AZ::ComponentTypeList m_systemComponents;
};
```

### Game Player Net Interest

Spelling out which entities the game player cares about is the role of the game player net interest rule (`MultiplayerSample::GamePlayerNetInterest`), and it holds the `GridMate::ProximityInterestRule`. How wide the player's interest reaches is governed by the `mps_interestRadius` console variable. To make the player entity, the Multiplayer sample follows the procedure below; its source lives in `dev\MultiplayerSample\Gem\Code\Source\Components\Spawn\PlayerSpawnComponent.cpp`.

```
void PlayerSpawnComponent::SpawnPlayerEntity()
{
    if (m_playerEntity == nullptr)
    {
        m_playerEntity = aznew AZ::Entity("Game Player");
        if (m_playerEntity)
        {
            m_playerEntity->CreateComponent<GamePlayerComponent>();
            m_playerEntity->CreateComponent<GamePlayerNetInterest>();
            m_playerEntity->CreateComponent<AzFramework::NetBindingComponent>();
            m_playerEntity->Init();
            m_playerEntity->Activate();
            AZ::EntityBus::MultiHandler::BusConnect(m_playerEntity->GetId());
        }
       ...
    }
}
```

`GamePlayerNetInterest::BindTargetEntity()` is where the rule gets built, and it fires once this entity's replica is bound. You'll find the source at `\dev\MultiplayerSample\Gem\Code\Source\Components\Networking\GamePlayerNetInterest.cpp`.

```
void GamePlayerNetInterest::BindTargetEntity(const AZ::EntityId& entityId)
{
	...
    PeerId peerId = InvalidReplicaPeerId;
    EBUS_EVENT_ID_RESULT(peerId, GetEntityId(), GamePlayerInterfaceBus, GetPeerId); // Find our own peer ID.
    ProximityInterestHandler* proximityInterest = nullptr;
    EBUS_EVENT_RESULT(proximityInterest, AzFramework::InterestManagerRequestsBus, GetProximityInterest);
    if (proximityInterest)
    {
        m_proximityRule = proximityInterest->CreateRule(peerId); // Finally, create the interest manager rule.
    }
     ...
}
```

Once the rule exists, you can assign the spatial information whenever you like. The Multiplayer sample leans on `OnTick` to keep the player's position current. There, `GamePlayerNetInterest` reads the latest transform of the player's location and updates the local proximity rule to match. That source sits in `GamePlayerNetInterest.cpp`.

```
void GamePlayerNetInterest::OnTick(float deltaTime, AZ::ScriptTimePoint time)
{
    ...
    AZ::Transform worldTM;
    EBUS_EVENT_ID_RESULT(worldTM, m_targetEntityId, AZ::TransformBus, GetWorldTM);
    // This updates your local proximity rules that define which entities you are interested in.
    m_proximityRule->Set(AZ::Aabb::CreateCenterRadius(worldTM.GetPosition(), m_interestRadius));
}
```

### Proximity Net Interest Component

For whatever entity it's attached to, the Proximity Net Interest component spells out that entity's attribute. It watches the entity's transform for changes and revises its internal attribute to suit, which lets the interest manager govern that entity's presence on peers according to each peer's game player net interest. Inside the **Entity Inspector**, this component shows up under the name **Proximity Interest attribute**.

Any entity subject to interest-manager filtering has the Proximity Net Interest component attached. It tracks transform changes coming from `TransformComponent` and updates its GridMate attribute to match. Below is the relevant snippet from `\dev\MultiplayerSample\Gem\Code\Source\Components\Networking\ProximityNetInterest.cpp`.

```
void ProximityNetInterestComponent::OnTransformChanged(const AZ::Transform& localTM, const AZ::Transform& worldTM)
{
    ...
    AZ::Aabb bbox = AZ::Aabb::CreateNull();
    CollisionInfo info;
    EBUS_EVENT_ID_RESULT(info, GetEntityId(), CollidableBus, GetCollisionInfo); // Get our bounding box.
    if (info.m_shape)
    {
        bbox = info.m_shape->GetEncompassingAabb();
    }
    m_attribute->Set(bbox); // Update GridMate::ProximityInterestAttribute value for the interest manager.
    ...
}
```

## Using Lumberyard Networking

### Using Lumberyard Networking

GridMate, Lumberyard's networking system, was built to use bandwidth efficiently and keep communication latency low. With GridMate's replica framework you can keep objects in sync over the network. Its session management hooks into the major online console services and handles peer-to-peer and client-server topologies along with host migration. GridMate further supports in-game achievements, leaderboards, and cloud-saved games via third-party social services like Steam. For a walkthrough of standing up a multiplayer project, see [Multiplayer Sample](sample-project-multiplayer-enhanced.md).

What follows covers the pieces that make up your Amazon Lumberyard game networking environment along with what you need to set it up. For details on a networking diagnostic tool, see [Profiler](profiler-intro.md).

**Topics**
+ [Tutorial: Getting Started with Multiplayer](network-multiplayer-gs.md)
+ [Overview](networking-overview.md)
+ [Synchronizing Game State Using Components](network-synchronizing-game-state-using-components.md)
+ [Synchronizing Game State Using Scripts](network-synchronizing-game-state-using-scripts.md)
+ [Using Encryption](network-encryption-intro.md)
+ [Controlling Bandwidth Usage](network-bandwidth-control.md)
+ [Using Bit Packing in Lumberyard Networking](network-bitpacking.md)
+ [Setting up a Lobby](network-lobby-setup.md)
+ [Creating Dedicated Servers](network-dedicated-server.md)
+ [Using the TCP Stream Driver](network-tcp-using.md)
+ [Using GridMate for Large-Scale Worlds](network-interest-manager-large-scale-worlds.md)
+ [Using Amazon GameLift](network-gamelift-using.md)
+ [Useful Console Commands](network-console-commands.md)

## Setting up a Lobby

### Setting up a Lobby

Out of the box, the Lumberyard engine doesn't hand you a particular lobby implementation; what it gives you instead is the code interface you need to build one yourself. That said, the [Multiplayer Gem](gems-system-gem-multiplayer.md) does supply some handy constructs for putting a lobby together, built on a basic lobby implementation that uses [components](component-components.md), which you can take as is or treat as a reference.

For more information, see the [Multiplayer Gem](gems-system-gem-multiplayer.md).
