# Multiplayer Sample: Troubleshooting

<a id="source-troubleshooting"></a>

Here are a handful of tips for sorting out connection trouble.
+ When clients can't find a server, confirm the server and client share a subnet so UDP discovery can work.
+ When clients can't reach a server, confirm the server and client are relying on the same key and certificate files.
+ Attempting to host or join a session may surface one of these error messages:

```
  Invalid Secure Socket configuration given for hosting a session. 
  Ensure that a Public and Private key are being supplied.
```

```
  Invalid Secure Socket configuration given for joining an encrypted session. 
  Ensure that a Certificate Authority is being supplied.
```

Clear these up by carrying out one of the following:
  + Run the `lmbr_waf configure` command to produce a set of certificates.
  + Drop your own suitably named certificates into the `MultiplayerSample/certificates` directory.

For more on self-signed certificates, see **Encryption** within the [Multiplayer Sample Network Features](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced-network-features.md) section, along with [About Self-Signed Certificates in the Multiplayer Sample](creating-a-dedicated-server.md).

**Topics**
+ [Building and Running the Sample](building-and-running-the-sample.md)
+ [MultiplayerLobby](building-and-running-the-sample.md)
+ [Game Overview](building-and-running-the-sample.md)
+ [Game Controls](game-controls.md)
+ [**Game CVars**](game-controls.md)
+ [Creating a Dedicated Server](creating-a-dedicated-server.md)
+ [Supported Platforms](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-supported-platforms)
+ [About Self-Signed Certificates in the Multiplayer Sample](creating-a-dedicated-server.md)
+ [Troubleshooting](troubleshooting.md#source-troubleshooting)
+ [Multiplayer Sample Gameplay Architecture](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced-architecture.md)
+ [Multiplayer Sample Network Features](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-multiplayer-enhanced-network-features.md)


Prerequisites: [owning command, object or section context](building-and-running-the-sample.md).
