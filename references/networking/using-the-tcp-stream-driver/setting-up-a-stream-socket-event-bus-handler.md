# Using the TCP Stream Driver

<a id="source-setting-up-a-stream-socket-event-bus-handler"></a> <a id="source-processing-a-server"></a> <a id="source-processing-a-client"></a> <a id="source-sending-and-receiving-data-from-the-stream-driver"></a>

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


Prerequisites: [owning command, object or section context](stream-connection-setup.md).
