# GridMate::StreamSocketDriverEventsBus

<a id="source-gridmatestreamsocketdrivereventsbus"></a> <a id="source-gridmatestreamsecuresocketdriver"></a> <a id="source-gridmatestreamsecuresocketdriverstreamsecuresocketdriverdesc"></a> <a id="source-security"></a>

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

For more on the cryptographic key and security certificate choices, see [Enabling Encryption](enabling-encryption/secure-socket-desc.md).

For more on putting the TCP stream driver to use, see [Using the TCP Stream Driver](using-the-tcp-stream-driver/stream-connection-setup.md).
