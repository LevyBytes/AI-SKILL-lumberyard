# Using Encryption: Using Encryption, Limitations, Implementation Support, Cipher

<a id="source-using-encryption"></a> <a id="source-using-encryption-1"></a> <a id="source-limitations"></a> <a id="source-implementation-support"></a> <a id="source-cipher"></a>

To encrypt all the UDP traffic flowing between clients and servers, GridMate relies on the [OpenSSL] implementation of [Datagram Transport Layer Security] (DTLS).

### Limitations

GridMate's encryption implementation comes with these limitations:
+  Support is limited to 64-bit Windows.
+  Only client-server topologies are supported.

### Implementation Support

The implementations that GridMate's encryption supports are:
+  Server and client authentication
+  Self-signed certificates
+  A single strong OpenSSL cipher

### Cipher

For every encrypted connection, GridMate uses this one OpenSSL cipher: `ECDHE-RSA-AES256-GCM-SHA384`.

The technologies that make up this cipher are listed in the table below:

**Cipher Technologies in GridMate**

| **Technology** | ** Role** | ** Description** |
| --- | --- | --- |
| ECDHE | Key exchange | [Ephemeral Elliptic Curve Diffie-Hellman] anonymous key agreement protocol |
| RSA | Peer authentication | RSA algorithm used to authenticate client and server |
| AES256 | Symmetric encryption cipher | [Advanced Encryption Standard] that uses a 256-bit key |
| GCM | [Block cipher mode of operation] | [Galois/Counter Mode] authenticated encryption algorithm |
| SHA384 | Hashing algorithm | [SHA-2] with a 384-bit digest size |

**Topics**
+ [Limitations](using-encryption.md)
+ [Implementation Support](using-encryption.md)
+ [Cipher](using-encryption.md)
+ [Building with Encryption](building-with-encryption.md)
+ [Enabling Encryption](enabling-encryption/secure-socket-desc.md)
