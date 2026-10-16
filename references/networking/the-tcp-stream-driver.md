# The TCP Stream Driver: The TCP Stream Driver, TCP Socket Driver Classes, GridMate::StreamSocketDriver

<a id="source-the-tcp-stream-driver"></a> <a id="source-the-tcp-stream-driver-1"></a> <a id="source-tcp-socket-driver-classes"></a> <a id="source-gridmatestreamsocketdriver"></a>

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
