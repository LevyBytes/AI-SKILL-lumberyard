# Using the TCP Stream Driver: Using the TCP Stream Driver, Stream Connection Setup, Constructing the TCP Socket Driver, Initializing the Socket Driver

<a id="source-using-the-tcp-stream-driver"></a> <a id="source-using-the-tcp-stream-driver-1"></a> <a id="source-stream-connection-setup"></a> <a id="source-constructing-the-tcp-socket-driver"></a> <a id="source-initializing-the-socket-driver"></a>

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
