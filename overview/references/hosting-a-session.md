# Hosting A Session, Joining A Session, Searching For A Session, Starting And Stopping The Session Service ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Hosting a Session; Joining a Session; Searching for a Session; Starting and Stopping the Session Service; The TCP Stream Driver; Using the TCP Stream Driver; Install SideFX Houdini plug\-ins for NVIDIA Blast.

## Hosting a Session

### Hosting a Session

Once the session service is up, you host a session by calling `IGridMate::HostSession()`. You supply the session settings and configuration through the `GridMate::SessionParams` argument, which serves as a base class for particular implementations of `GridMate::SessionService.`

****

| Implementation of `GridMate::SessionService` | Implementation of `GridMate::SessionParams` |
| --- | --- |
| GridMate::LANSessionService | GridMate::LANSessionParams |

### GridMate::SessionParams

`GridMate::SessionParams` supports the parameters listed in the table below.

****

| **Parameter** | **Required** | **Default** | **Description** |
| --- | --- | --- | --- |
| m_localMember | Yes |  | This is not required for a LAN session, only for consoles. |
| m_topology | No | `ST_PEER_TO_PEER` | `ST_CLIENT_SERVER`: A client is only connected to the server. `ST_PEER_TO_PEER`: A client is connected to all other clients. |
| m_peerToPeerTimeout | No | 10000 | The time without a response, in seconds, after which a peer is disconnected. |
| m_numPublicSlots | Yes |  | The maximum number of players that can join the session. |

### GridMate::LANSessionParams

One extra parameter comes with `GridMate::LANSessionParams`.

****

| **Parameter** | **Required** | **Default** | **Description** |
| --- | --- | --- | --- |
| m_port | No | 0 | The port to monitor for search requests from other clients. If 0, this session is hidden to searches. Otherwise, the port number falls in the range from 1 through 65536. |

### Events

GridMate session service events are described in the table below.

****

| **Event** | **Description** |
| --- | --- |
| OnSessionCreated | A new session has just been created. |
| OnMemberJoined | A player has joined the session. |
| OnMemberLeaving | A player has left the session. |

### Examples

In the example that follows, a session is hosted. It presumes that GridMate is already initialized and a session service is registered.

```
bool MyClass::HostSession()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::LANSessionParams params;
        params.m_topology = Gridmate:ST_CLIENT_SERVER;
        params.m_numPublicSlots = 10;
        params.m_port = 10000;
        params.m_flags = 0;
        params.m_localMember = gridMate->GetOnlineService()->GetUser();

GridMate::Session session = gridMate->HostSession(¶ms, GridMate::CarrierDesc());
        if(session != nullptr)
        {
            // Failed to create the session..
            return true;
        }
    }
    return false;
}
```

## Joining a Session

### Joining a Session

There are two routes to joining a session:
+ [Searching for a Session](network-session-service-searching.md) and then passing a `GridMate::SearchInfo` object pulled from the results.
+ Going straight into an existing game session with a `GridMate::SessionIdIffo` object.

Whichever route you take, you join with one of the overloaded `IGridMate::JoinSession()` functions once the session service has started.

**Note**
At present, the `GridMate::JoinParams` argument supports no parameters.

### Events

The GridMate session join events appear in the table below.

****

| **Event** | **Description** |
| --- | --- |
| OnSessionJoined | The client has been successfully added to the session. |
| OnMemberJoined | A player has joined the session. |
| OnMemberLeaving | A player has left the session. |

### Example

Here a session located by a previous session search is joined.

```
void MyClass::OnGridSearchComplete(const GridMate::GridSearch* search)
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        if(search->GetNumResults() > 0)
        {
            GridMate::Session* session = gridMate->JoinSession(search->GetResult(0), GridMate::JoinParams(), GridMate::CarrierDesc());
        }
    }
}

void MyClass:OnSessionJoined(GridMate::GridSession* session)
{
    // Joined the session successfully
}
```

## Searching for a Session

### Searching for a Session

Searching for a session means calling `GridMate::StartGridSearch()` after the session service is running. You provide the session settings and configuration in the `GridMate::SearchParams`, which serves as a base class for particular implementations of `GridMate::SessionService`.

****

| Implementation of `GridMate::SessionService` | Implementation of `GridMate::SearchParams` |
| --- | --- |
| GridMate::LANSessionService | GridMate::LANSearchParams |

### GridMate::SearchParams

`GridMate::SearchParams` supports the parameters listed in the table below.

****

| Parameter | Required | Default |
| --- | --- | --- |
| m_localMember | Yes |  |
| m_maxSessions | No | 8 |
| m_timeOutMs | No | 2000 |
| m_version | No | 1 |

### GridMate::LANSearchParams

These extra parameters come with `GridMate::LANSessionParams`.

****

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| m_serverAddress | No | Empty | The address of a server to search for. If empty, a broadcast address is used. |
| m_serverPort | Yes |  | The port that game servers monitor for searches. |
| m_broadcastFrequencyMs | No | 1000 | The interval, in milliseconds, between search broadcast requests. |

### Search Results

Finishing a search triggers the `OnGridSearchComplete()` event, and you find the results inside the `GridMate::GridSearch` argument.

An array of search results lives inside `GridMate::GridSearch`.

For the array's length, call `GridMate::GridSearch::NumResults()`.

For a single result, call `GridMate::GridSearch::GetResult()`.

More about the session — for instance, how many player slots are in use versus free — is carried in the `GridMate::SearchInfo` object, which you can feed into [Joining a Session](network-session-service-joining.md).

### Events

The GridMate session search events appear in the table below.

****

| Event | Description |
| --- | --- |
| OnGridSearchStart | A grid search has started. |
| OnGridSearchComplete | A grid search has finished and contains the results. |

### Examples

The next example hunts for every session that's available. It presumes GridMate is initialized, a session service is registered, and the `MyClass` class is listening for session events.

```
void MyClass::StartSearch()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::LANSearchParams params;
        params.m_serverPort = 20000;
        params.m_localMember = gridMate->GetOnlineService()->GetUser();
        gridMate->StartGridSearch(¶ms);
    }
}

void MyClass::OnGridSearchComplete(GridMate::GridSearch* search)
{
    if(search->GetNumResults() > 0)
    {
        // Found sessions that match the specified criteria
    }
}
```

## Starting and Stopping the Session Service

### Starting and Stopping the Session Service

Hosting or joining sessions is the job of the session service, represented by the `GridMate::SessionService` abstract class.

At creation time, a session service takes a descriptor class derived from `GridMate::SessionServiceDesc` as one of its constructor arguments.

Here are the `GridMate::SessionService` implementations that ship with the base Lumberyard engine.

****

| Implementation | Descriptor | Description |
| --- | --- | --- |
| GridMate::LANSessionService | GridMate::SessionServiceDesc | Sessions hosted over a local area network. |

### Starting a Session Service

Each `GridMate::IGridMate` instance can hold no more than one session service.

**Note**
Trying to register more than one session service raises an assert and replaces whatever session service was registered before.

There are two ways to get a session service running:
+ Build a session service object and register it with GridMate.
+ Register a session service object that already exists with GridMate.

****

| Starting Method | Details |
| --- | --- |
| GridMate::StartGridMateService() | Creates a session service object and registers it with GridMate::IGridMate. |
| GridMate::RegisterService() | Registers an existing session service object with GridMate::IGridMate. |

### Stopping a Session Service

How you stop the session service comes down to how you started it.

****

| Starting Method | Stopping Method | Details |
| --- | --- | --- |
| GridMate::StartGridMateService() | See details. | The session service is stopped when GridMate::IGridMate is destroyed by using the GridMate::GridMateDestroy() method. |
| GridMate::RegisterService() | GridMate::UnregisterService() | The session is service is stopped and memory freed when GridMate::UnregisterService() is called. |

### Examples

GridMate is assumed to be initialized in the examples that follow.

### Starting and Stopping with GridMate::StartGridMateService

This example relies on `GridMate::StartGridMateService`.

```
void MyClass::StartSessionService()
{
    IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        // The session service is started and will be stopped when IGridMate is destroyed.
        GridMate::SessionServiceDesc desc;
        GridMate::StartGridMateService<GridMate::LANSessionService>(gridMate, desc);
    }
}
```

### Starting and Stopping with GridMate::RegisterService() and GridMate::UnregisterService()

This example relies on `GridMate::RegisterService()` together with `GridMate::UnregisterService()`.

```
void MyClass::StartSessionService()
{
    IGridMate* gridMate = gEnv->pNetwork->GetGridMate()
    GridMate::SessionService* sessionService = nullptr;

if(gridMate)
    {
        GridMate::SessionServiceDesc desc;
        sessionService = aznew GridMate::LANSessionService(desc);
        gridMate->RegisterService(sessionService);
    }

return sessionService;
}

void MyClass::StopSessionService(GridMate::SessionService* sessionService)
{
    IGridMate* gridMate = gEnv->pNetwork->GetGridMate()

if(gridMate)
    {
        // Unregister the session service and free the session service pointer.
        gridMate->UnregisterService(sessionService);
    }
}
```

## The TCP Stream Driver

### The TCP Stream Driver

From Lumberyard version 1.10 onward, the GridMate library ships a TCP socket driver alongside the UDP driver it already had. TCP differs from UDP in that it relies on direct connections, which means there must be a listening port and an established server endpoint for clients to reach. GridMate also throws in an event bus that picks up stream connect and disconnect events for TCP.

### TCP Socket Driver Classes

Four public classes in the GridMate namespace make up the TCP socket driver and deal with TCP packet traffic.

### GridMate::StreamSocketDriver

The methods on this socket driver deal with TCP connections.

**Stream Socket Methods**

| Action | Method |
| --- | --- |
| Establish a direct connection to a listening server | ResultCode ConnectTo(const SocketDriverAddressPtr& addr) |
| Break an established TCP connection | ResultCode DisconnectFrom(const SocketDriverAddressPtr& addr); |
| Start accepting connections to the server | ResultCode StartListen(AZ::s32 backlog); |
| Stop the server from accepting connections | `ResultCode StopListen();`  This call does not shut down the driver. You can start monitoring after the call. |
| Poll the number of established connections | AZ::u32 GetNumberOfConnections() const; |
| Query whether a remote address endpoint is connected | bool IsConnectedTo(const SocketDriverAddressPtr& to) const; |
| Query whether the driver is actively listening for new connections | bool IsListening() const; |

### GridMate::StreamSocketDriverEventsBus

The methods on this socket driver event bus pick up connection and disconnection events.

**Stream Socket Events Bus Methods**

| Callback that occurs when | Method |
| --- | --- |
| The socket driver establishes a connection | virtual void OnConnectionEstablished(const SocketDriverAddress& address); |
| The socket driver detects a removed connection | virtual void OnConnectionDisconnected(const SocketDriverAddress& address); |

### GridMate::StreamSecureSocketDriver

On the secure stream socket driver, the method below sets up the driver's cryptographic data. Before the key and/or certificate are configured, it invokes the `Initialize()` method.

```
ResultCode InitializeSecurity(AZ::s32 familyType, const char* address, AZ::u32 port, AZ::u32 receiveBufferSize, AZ::u32 sendBufferSize, StreamSecureSocketDriverDesc& desc);
```

### GridMate::StreamSecureSocketDriver::StreamSecureSocketDriverDesc

To configure the cryptographic key, certificates, and options, the secure stream socket driver needs a description structure. That structure carries the members below.

****

| Member | Description |
| --- | --- |
| const char* m_privateKeyPEM; | A base64 encoded PEM format private key that is used on the server only. |
| const char* m_certificatePEM; | A base64 encoded PEM format certificate. This public certificate encrypts the Transport Layer Security (TLS) handshake. |
| const char* m_certificateAuthorityPEM; | A base64 encoded PEM format CA root certificate. |
| bool m_authenticateClient; | Ensures that both the client and server authenticate the PEM certificate. This setting is made on the server. The default is false; only the server is authenticated by default. |

### Security

If you like, you can pair the OpenSSL library with the TCP socket driver so that every bit of streamed network traffic between server and clients is encrypted. As of now in Lumberyard, this security capability works only on the Windows and Linux operating systems. The `GridMate::StreamSecureSocketDriver` class is where the TCP socket driver puts these security features into effect.

Configure the server-side cryptographic keys and certificates like the example below.

```
GridMate::StreamSecureSocketDriver server;
GridMate::StreamSecureSocketDriver::StreamSecureSocketDriverDesc desc;
desc.m_certificatePEM = myCertPEM;
desc.m_privateKeyPEM = myPrivateKeyPEM;
const AZ::u16 port = 5555;
server.InitializeSecurity(GridMate::Driver::BSD_AF_INET, nullptr, port, 1024*64, 1024 * 64, desc);
```

In place of the stream socket driver's `Initialize()` method, you call the `InitializeSecurity()` method here. The secure driver description also lets you switch on client-side certificate authentication, though by default only the server side is checked.

Setting up the client mirrors the server side except that no private key is needed, as the code example below shows.

```
GridMate::StreamSecureSocketDriver client;
GridMate::StreamSecureSocketDriver::StreamSecureSocketDriverDesc desc;
desc.m_certificateAuthorityPEM = myPublicCertPEM;
client.InitializeSecurity(GridMate::Driver::BSD_AF_INET, nullptr, 0, 1024 * 64, 1024 * 64, desc);
```

For more on the cryptographic key and security certificate choices, see [Enabling Encryption](network-encryption-enabling.md).

For more on putting the TCP stream driver to use, see [Using the TCP Stream Driver](network-tcp-using.md).

## Using the TCP Stream Driver

### Using the TCP Stream Driver

Putting the TCP stream socket driver to work means setting connection parameters for the internal buffers, a listening port, and the cap on connections.

Once you've constructed the new stream driver, the socket driver is ready for either server-side or client-side work. On the server side, the driver can watch for connections. On the client side, it can dial a server's endpoint address and port.

Call the `StartListen()` method to have the server begin taking new connections. As clients connect or drop, the socket driver pushes events out through the event bus.

While configuring the carrier instance, invoke `StartListen()` for servers and `ConnectTo()` for clients. You're free to do this before assigning the `CarrierDesc` structure's `m_driver` member.

### Stream Connection Setup

Constructing a stream socket driver means handing it three things: a connection ceiling (clients use 1), the largest packet size, and the byte counts for the inbound and outbound internal traffic buffers.

Get the socket driver ready with the `Initialize()` method and a socket family — both IPv4 and IPv6 work. Provide binding parameters along with socket buffer sizes. To spool streamed traffic during the `Update()` call, the driver leans on internal buffers. GridMate handles the `Update()` call whenever it is using the carrier instance.

### Constructing the TCP Socket Driver

The code example below demonstrates constructing the TCP socket driver.

```
// Specify the maximum number of connections that the server accepts.
const AZ::u32 maxConnections = 32;

// Specify the largest packet to be sent.
const AZ::u32 maxPacketSize = 1024 * 64;

// Specify the size of the internal byte buffer that stores incoming bytes from the socket.
const AZ::u32 inboundBufferSize = 1024 * 64;

// Specify the size of the internal byte buffer that stores outbound bytes to the socket.
const AZ::u32 outboundBufferSize = 1024 * 64;
GridMate::StreamSocketDriver server(maxConnections, maxPacketSize, inboundBufferSize, outboundBufferSize);
```

Keep these points in mind:
+ Bytes are the unit for the sizes.
+ The maximum packet size ought to be no larger than the outbound buffer size.
+ Application memory holds both buffer sizes.

### Initializing the Socket Driver

The code example below demonstrates initializing the TCP socket driver.

```
// For IPv4, specify driver BSD_AF_INET. For IPv6, specify BSD_AF_INET6.
const AZ::s32 familyType = GridMate::Driver::BSD_AF_INET;

// Specify the address of the Ethernet card to bind to.
const char* address = "127.0.0.1";

// Specify the port for the server to monitor.
const AZ::u32 serverPort = 2017;

// Specify that TCP sockets cannot send broadcast packets.
const bool isBroadcast = false;

// Set the receive buffer size for each new socket.
const AZ::u32 receiveBufferSize = 1024 * 256;

// Set the send buffer size for each new socket.
const AZ::u32 sendBufferSize = 1024 * 64;
server.Initialize(familyType, address, serverPort, isBroadcast, receiveBufferSize, sendBufferSize);
```

Keep these points in mind:
+ Server and client both need to use the same socket family `AF_*` type.
+ Passing `nullptr` for the address binds to every available network interface.
+ Because a TCP socket can't send broadcast packets, the `isBroadcast` flag stays `false` at all times.
+ Given in bytes, the receive and send buffer sizes correspond to the TCP stack's buffer size for the socket.

### Setting Up a Stream Socket Event Bus Handler

Connection events from GridMate's stream socket driver are watched by an event bus handler instance. A basic stream socket event handler is shown in the code below.

```
struct ConnectionHandler : public GridMate::StreamSocketDriverEventsBus::Handler
{
    ConnectionHandler(GridMate::IGridMate* gridMate)
    {
        m_ConnectionCount = 0;
        GridMate::StreamSocketDriverEventsBus::Handler::BusConnect(gridMate);
    }
    ~ConnectionHandler()
    {
        m_ConnectionCount = -1;
        GridMate::StreamSocketDriverEventsBus::Handler::BusDisconnect();
    }
    void OnConnectionEstablished(const SocketDriverAddress& address) override
    {
        m_ConnectionCount++;
    }
    void OnConnectionDisconnected(const SocketDriverAddress& address) override
    {
        m_ConnectionCount--;
    }
    bool DidConnect()
    {
        return m_ConnectionCount > 0;
    }
    AZ::s32 m_ConnectionCount;};
```

### Processing a Server

Having constructed and initialized the stream socket driver, call the `StartListen()` method to tell the server to take clients. A `backlog` parameter on `StartListen()` caps how many incoming connection requests are allowed. Successful connections are emitted by the driver onto its event bus.

When you're done with the server process — but ahead of shutting GridMate down — call the `StopListen()` method. The `DisconnectFrom()` method on the server's driver instance lets you drop a client.

### Processing a Client

Connecting a client to a server starts with creating a socket driver address. Kick off the connection by calling the `ConnectTo()` method. As soon as the stream socket driver links up with the server, it emits a connect event.

The client code drops off the server with the `DisconnectFrom()` method. When the server disconnects from the client gracefully, the driver emits a disconnect event.

### Sending and Receiving Data from the Stream Driver

Sending and receiving data through the stream driver works with the `Send()` and `Receive()` methods, exactly as it does on the UDP driver.

On a send as well as a receive, keep the `data` and `data size` values at or above the maximum packet size. Should `Send()` return anything other than `GridMate::Driver::EC_OK`, the connection to the remote endpoint is already closed.

How many bytes were written into the data buffer is what the `Receive()` method hands back. A return of zero (0) bytes together with a result code of `GridMate::Driver::EC_OK` means there are no further packets waiting to be read.

## Install SideFX Houdini plug\-ins for NVIDIA Blast

### Install SideFX Houdini plug-ins for NVIDIA Blast

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Building NVIDIA Blast assets requires you to install a collection of plug-ins and Houdini Digital Assets for SideFX Houdini.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

**Contents**
+ [Install NVIDIA Blast plug-ins](#nvidia-blast-plugin-install)
+ [Enable the Blast tool shelf](#nvidia-blast-tool-enable)

### Install NVIDIA Blast plug-ins

**To install plug-ins**

1. Run `install_plugin.bat` out of the `houdini` directory at `lumberyard_installation\dev\Gems\Blast\houdini`.

1. When prompted, give the installer script administrator privileges.

The plug-ins get installed across various directories under `C:\Users\user_name\Documents\houdini18.0\`.

1. To confirm the install worked, look for the files below in your Houdini user directory.

These three files belong in the `C:\Users\user_name\Documents\houdini18.0\otls` directory:
   + `blastExport.hda`
   + `fractureHierarchy.hda`
   + `fractureSingle.hda`

These three files belong in the `C:\Users\user_name\Documents\houdini18.0\toolbar` directory:
   + `default.shelf`
   + `Fracture.shelf`
   + `shelf_tool_assets.json`

These five files belong in the `C:\Users\user_name\Documents\houdini18.0\dso` directory:
   + `BlastExportPlugin.dll`
   + `BlastExportPlugin.exp`
   + `BlastExportPlugin.ilk`
   + `BlastExportPlugin.lib`
   + `BlastExportPlugin.pdb`

The `C:\Users\user_name\Documents\houdini18.0\dependencies` directory holds eleven `NvBlast*.dll` files plus four `PhysX*.dll` files.

1. Check that the installation script appended your `houdini` user directory to the Windows **PATH** environment variable:

`C:\Users\user_name\Documents\houdini18.0\`

**Note**
Should Houdini already be running when you install the NVIDIA Blast tools for Houdini, restart it so the changes take hold.

**Important**
On some Houdini installs, the Houdini user directory ends up at `C:\Users\user_name\houdini18.0\` instead of inside `Documents`. If Houdini fails to load the NVIDIA Blast tools, check whether a user directory exists at `C:\Users\user_name\houdini18.0\`. When that directory is present and holds Houdini files such as `dso.cache`, move the files listed above into `C:\Users\user_name\houdini18.0\` and add `C:\Users\user_name\houdini18.0\` to the **PATH** environment variable.

### Enable the Blast tool shelf

A tool shelf comes with the NVIDIA Blast installation for Houdini, and enabling it speeds up authoring assets for NVIDIA Blast.

**To enable the Blast tool shelf**

1. In Houdini, pick the **+** button on the far right of the **Toolbar**.

1. Off the list, pick **Shelves** to reveal the **Shelf list**.

1. Off the **Shelf list**, pick **Fracture tools for Blast** to drop the shelf onto the **Toolbar**.
