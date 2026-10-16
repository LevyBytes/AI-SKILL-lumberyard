# Enabling Encryption: Enabling Encryption, SecureSocketDesc, Server Authentication Only, Client and Server Authentication, Self-signed Certificates

<a id="source-enabling-encryption"></a> <a id="source-enabling-encryption-1"></a> <a id="source-securesocketdesc"></a> <a id="source-server-authentication-only"></a> <a id="source-client-and-server-authentication"></a> <a id="source-self-signed-certificates"></a>

Follow the steps below to turn on encryption with OpenSSL in a GridMate session.

**To enable encryption in a GridMate session**

1. Set the encryption parameters by creating a `SecureSocketDesc` instance. [SecureSocketDesc](secure-socket-desc.md) describes the parameters.

1. Build a `SecureSocketDriver` instance that takes in the `SecureSocketDesc` instance. That `SecureSocketDesc` instance has to stay alive for the whole GridMate session.

1. Ahead of hosting or joining a GridMate session, define `CarrierDesc` by pointing the `CarrierDesc::m_driver` property at the `SecureSocketDriver` instance. Without a `SecureSocketDriver` instance, an unencrypted driver takes over and communication runs in plaintext.

1. You can dispose of the `SecureSocketDriver` instance once the GridMate session ends — ideally inside the `OnSessionDelete` event on the `SessionEventBus`.

Sample code for these steps appears in the [GridMate Session Encryption Example](grid-mate-session-encryption-example.md) at the bottom of this topic.

### SecureSocketDesc

`SecureSocketDriver`'s constructor needs a `SecureSocketDesc` object carrying every bit of encryption configuration the secure connection requires. The table below describes the configuration parameters.

**SecureSocketDesc Configuration Parameters**

| **Parameter** | **Description** |
| --- | --- |
| m_privateKeyPEM | Base-64 encoded string PEM private key. |
| m_certificatePEM | Base-64 encoded string PEM public certificate. |
| m_certificateAuthorityPEM | Base-64 encoded string PEM certificate authority. |
| m_authenticateClient | If set to 1, the client is expected to provide a signed certificate for authentication. To implement this, m_certificatePEM must be set on the client, and the server needs to set up m_certificateAuthorityPEM. The default setting is 0. |

### Server Authentication Only

Reach for the server-authentication-only configuration when the client just needs to confirm that the server it connects to is genuine. The server holds a secret private key plus a public certificate that a certificate authority has signed. This is the configuration you'll see most.

**Server Authentication Only Configuration**

| Role | Parameters |
| --- | --- |
| Client | m_certificateAuthorityPEM |
| Server | m_privateKeyPEM, m_certificatePEM, m_certificateAuthorityPEM |

### Client and Server Authentication

Choose this configuration when both sides must verify each other — the client confirming the server and the server confirming the client. Each side carries its own unique private key and the matching signed public certificate.

The two can share or reuse one certificate authority, but every peer needs its own unique keys and certificates.

**Client and Server Authentication Configuration**

| Role | Parameters |
| --- | --- |
| Client | m_privateKeyPEM, m_certificatePEM, m_certificateAuthorityPEM |
| Server | m_privateKeyPEM, m_certificatePEM, m_certificateAuthorityPEM |

### Self-signed Certificates

Self-signed certificates are fine for development work.

**Warning**
 Keep self-signed certificates out of any production environment.

With self-signed certificates, no certificate authority is around to sign the public certificates. To get by without a certificate authority, set `m_certificateAuthorityPEM` to match `m_certificatePEM`.
