# Overview, Using Gridmate For Large Scale Worlds, Using Lumberyard Networking, Setting Up A Lobby

<a id="source-overview-using-gridmate-for-large-scale-worlds-using-lumberyard-networking-setting-up-a-lobby"></a> <a id="source-overview"></a> <a id="source-overview-1"></a> <a id="source-overview-2"></a> <a id="source-netbinding"></a> <a id="source-gridmate"></a> <a id="source-replica"></a> <a id="source-session"></a> <a id="source-carrier"></a> <a id="source-driver"></a> <a id="source-other-gridmate-features"></a> <a id="source-crynetwork-backward-compatibility-deprecated"></a>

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
+ [NetBinding](gridmate-networking-and-lobby-setup.md)
+ [GridMate](gridmate-networking-and-lobby-setup.md)
+ [Other GridMate Features](gridmate-networking-and-lobby-setup.md)
+ [CryNetwork Backward Compatibility (Deprecated)](gridmate-networking-and-lobby-setup.md)
+ [Networking Architecture](networking-architecture.md)
+ [Carrier](gridmate-networking-and-lobby-setup.md)
+ [Marshalling](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-marshalling.md)
+ [Sessions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-session-service.md)
+ [Replicas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas.md)
+ [Replica Manager](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-replica-manager.md)
