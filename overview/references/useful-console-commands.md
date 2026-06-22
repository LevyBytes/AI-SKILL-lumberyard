# Useful Console Commands, Creating Dedicated Servers, Using Delta Compression In Lumberyard Networking, Building With Encryption ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Useful Console Commands; Creating Dedicated Servers; Using Delta Compression in Lumberyard Networking; Building with Encryption; Enabling Encryption; Using Encryption; Troubleshooting Amazon GameLift integration; Using Amazon GameLift.

## Useful Console Commands

### Useful Console Commands

Reach for the commands below in Lumberyard whenever you're working against a network server.

**`gm_debugdraw debug_draw_level`**
Chooses the debug draw level. Its parameter is a number whose bits act as flags selecting which debug data gets drawn. Setting it to 1, for instance, brings up an overlay of GridMate network statistics and information.
The bit flags available come from the `DebugDrawBits` enum, listed here:

```
enum DebugDrawBits
        {
            Basic           = BIT(0),
            Trace           = BIT(1),
            Stats           = BIT(2),
            Replicas        = BIT(3),
            Actors          = BIT(4),
            EntityDetail    = BIT(5),

Full            = Basic | Trace | Stats | Replicas | Actors,
            All             = 0xffffffff,
        };
```

**`gm_disconnectDetection`**
A value of 0 turns disconnect detection off. That helps while you debug a server or client and would rather not get dropped as you step through code. It defaults to 1.

**`gm_dumpstats`**
Writes GridMate's network profiling stats out to a file.

**`gm_dumpstats_file`**
 Names the file that GridMate's profiling stats get written to. It defaults to `net_profile.log`.

**`gm_net_simulator`**
Switches on the GridMate network simulator so you can model latency, packet loss, bandwidth caps, and similar conditions. Type `gm_net_simulator help` to see the options.

**`gm_setdebugdraw`**
Brings up an overlay of detailed GridMate networking statistics and information. It's a friendlier helper for **`gm_debugdraw debug_draw_level`**. The parameters it takes are `Basic`, `Trace`, `Stats`, `Replicas`, and `Actors`.

**`gm_stats_interval_msec`**
Sets how often, in milliseconds, network profiling statistics are gathered. It defaults to 1000.

**`gm_tracelevel trace_level`**
Sets GridMate's debugging trace verbosity. It defaults to 0; larger numbers mean more verbosity, with 1 through 3 being typical.

**`mpstart [<local_port>]`**
Begins a LAN session by bringing up the network system and, optionally, naming the local UDP port that opens the socket. Port 64090 is the default. Pass 0 to grab the ephemeral port. Handy when you want a client to reach a server on the same machine.

**`mphost`**
Starts a session as the host. The server waits for incoming connections on whichever port `mpstart` set.

**`mpjoin [<server_addr>] [<server_port>]`**
Joins a server at the optional `<server_addr>` and `<server_port>`. Those default to `localhost` and `64090`.

**`map <map_name>`**
Loads the level named by the given map. Swap `<map_name>` for the map you intend to load. Type **map** and then hit the tab key to list the available levels.

**`mpdisconnect`**
Ends the current game instance session.

**`sv_port` *local_port***
Names the local UDP port that opens the socket. Port 30090 is the default. Pass 0 to grab the ephemeral port. Handy when you want a client to reach a server on the same machine.

## Creating Dedicated Servers

### Creating Dedicated Servers

Lumberyard lets you produce a game build that runs on a headless dedicated server. Such a build leaves out the packages and modules a headless server has no use for, which gives it a smaller compiled footprint.

### Resources to Include

Whatever resources the game needs to run on the client must go into the package you build for the dedicated server. Lumberyard's asset pipeline can drop resources the server doesn't need. For details, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

### Client and Server

Unlike Amazon GameLift, which divides sessions between client and server, Lumberyard does not. The recommendation is to keep critical server logic off of clients and to leave client data out of the server package.

### Waf Build Configuration

To turn out a dedicated server build for local use or for upload to Amazon GameLift, append the `_dedicated` label to your Waf build configuration. For more on setting up the dedicated server with Waf, see [Creating a Dedicated Server](sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-creating-a-dedicated-server). That topic sits inside the [Multiplayer Sample](sample-project-multiplayer-enhanced.md), which includes a dedicated-server example.

### Linux Support

There's a Linux build of the dedicated server in Lumberyard. To learn how to compile and build dedicated server packages on Linux, see [Creating Lumberyard Executables for Linux](linux-intro.md).

## Using Delta Compression in Lumberyard Networking

### Using Delta Compression in Lumberyard Networking

Lumberyard networking's delta compression feature is there to cut down the network traffic that [dataset](network-replicas-data-sets.md) updates produce.

Out of the box, whenever an uncompressed dataset changes, GridMate spreads that change by sending the dataset's entire contents across the network. You declare such a dataset like this:

```
GridMate::DataSet<float> m_myFloat;
```

Each update to that dataset costs four bytes on the wire. To shrink it, apply a compression marshaler such as the `HalfMarshaler` from `lumberyard_version\dev\Code\Framework\GridMate\GridMate\Serialize\CompressionMarshal.h`.

The syntax below declares a dataset that runs through the `HalfMarshaler` compression marshaler:

```
GridMate::DataSet<float, HalfMarshaler> m_myFloat;
```

That marshaler brings the network payload down to two bytes, though you give up a little precision for it.

### Delta Compression Overview

From Lumberyard version 1.18 onward, GridMate's delta compression feature can take the payload down further still — to a single byte per dataset update.

Delta compression trims the payload by transmitting only what changed (the "delta") rather than the whole dataset. Take a float moving from 0.2 to 0.3: you can express that as +0.1 and pack it into one byte. Against a plain dataset, that cuts the average float payload by 66 percent, or by 50 percent measured against a half-marshaler-compressed dataset.

Delta compressed datasets are supported in GridMate for the two types used most: `float` and `AZ::Vector3`.

Here's the syntax for declaring delta compressed datasets.

```
#include <GridMate/Replica/DeltaCompressedDataSet.h>
DeltaCompressedDataSet<float, 5> m_myDeltaCompressedFloat;
DeltaCompressedDataSet<AZ::Vector3, 1> m_myDeltaCompressedVector3;
```

As a template, `DeltaCompressedDataSet` expects two parameters or more — first a type, then an unsigned integer giving the delta range. That range parameter is explained just below.

### Delta Range

Unique to delta compression datasets, the delta range parameter sets how precise the delta compression is. It behaves as a threshold: once the dataset shifts by more than the delta range, the whole dataset gets sent.

Back in the earlier example, with a starting value of 0, changes that stay between -5 and +5 collapse into one byte.

For the math, delta compression's precision is twice the delta range divided by 255, which is one byte's worth of size. So a delta range of 5 yields a precision of `5*2/255=0.04`.

**Important**
Watch your values' precision needs closely. The finest precision a `DeltaCompressedDataSet` can reach uses a delta range of 1, as below:

```
DeltaCompressedDataSet<float, 1> m_highestPrecisionExample;
```
That gives a precision of `1*2/255=0.0078`.

**Note**
One way around this precision floor is to switch the unit you measure in. Send millimeters instead of meters, for example.

### Calculating Payload Reduction

Say a delta compressed dataset is declared like this:

```
DeltaCompressedDataSet<float, 5> m_myDeltaCompressedFloat;
```

When a change comes in under five (the configurable value in the second template parameter), the update is delta-encoded into one byte. Anything larger sends a full value.

The table below traces how a sample delta compressed dataset behaves, in chronological order.

****

| Chronological Order | Value | Bytes Sent | Description |
| --- | --- | --- | --- |
| 1 | 0.0 | 4 | Because this is the first value, it is sent as a full update. |
| 2 | 0.1 | 1 | The change is less than five, so a one-byte delta is sent. |
| 3 | 4.9 | 1 | The change is still less than five, so a one-byte delta is sent. |
| 4 | 5.1 | 4 | The change is greater than five, so a full update is sent. |
| 5 | 5.3 | 1 | The change since the last full update is less than five (`5.3-5.1=0.2`), so a one-byte delta is sent. |

Over time, a slowly changing float value works out to about 1.4 bytes per update.

### AZ::Vector3 Values

How compressed float datasets behave carries over to delta compression of `AZ::Vector3` values too. The difference is that each of the vector's coordinate values packs into one byte, for at least three bytes total. That stacks up well against the twelve bytes an uncompressed `AZ::Vector3` value demands.

## Building with Encryption

### Building with Encryption

Pulling the GridMate library into your project brings encryption support along automatically. That said, since the GridMate library links statically, you first have to tweak the [WAF build script](waf-using-module.md) (wscript) that uses GridMate.

### Building Your Project with Encryption

Putting encryption to work with GridMate means editing your `.wscript` file to add a GridMate dependency, link the OpenSSL library, and point at the OpenSSL library paths.

**To modify your .wscript file to use OpenSSL with GridMate**

1. Add the line below to create a dependency on GridMate:

```
   use = ['GridMate']
   ```

1.  Add the line below to link the OpenSSL library:

```
   win_lib = ['ssleay32', 'libeay32']
   ```

1. Add the OpenSSL library paths, as shown below. Inside the Lumberyard install directory, these paths sit in the `dev\Code\SDKs\OpenSSL\lib\` folder:

```
   win_x64_debug_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_debug') ],
   win_x64_profile_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_release_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_debug_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_debug') ],
   win_x64_profile_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ],
   win_x64_release_dedicated_libpath = [ bld.Path('Code/SDKs/OpenSSL/lib/vc120_x64_release') ]
   ```

### Building Without Encryption

When your project uses GridMate but has no need for encryption support, make sure the `GridMateForTools` line appears in your `.wscript` file:

```
use = ['GridMateForTools']
```

## Enabling Encryption

### Enabling Encryption

Follow the steps below to turn on encryption with OpenSSL in a GridMate session.

**To enable encryption in a GridMate session**

1. Set the encryption parameters by creating a `SecureSocketDesc` instance. [SecureSocketDesc](#network-encryption-enabling-securesocketdesc) describes the parameters.

1. Build a `SecureSocketDriver` instance that takes in the `SecureSocketDesc` instance. That `SecureSocketDesc` instance has to stay alive for the whole GridMate session.

1. Ahead of hosting or joining a GridMate session, define `CarrierDesc` by pointing the `CarrierDesc::m_driver` property at the `SecureSocketDriver` instance. Without a `SecureSocketDriver` instance, an unencrypted driver takes over and communication runs in plaintext.

1. You can dispose of the `SecureSocketDriver` instance once the GridMate session ends — ideally inside the `OnSessionDelete` event on the `SessionEventBus`.

Sample code for these steps appears in the [GridMate Session Encryption Example](#network-encryption-enabling-example) at the bottom of this topic.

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

### GridMate Session Encryption Example

The code snippet below switches on encryption in a GridMate session.

```
class MyClass : public GridMate::SessionEventBus::Handler
{
public:
  void OnSessionDelete(GridMate::GridSession* session) override;

private:
  GridMate::SecureSocketDriver* m_secureDriver;
};

void MyClass::JoinSession() {
  // ...

// Create an instance of SecureSocketDesc and set its encryption parameters.
  GridMate::SecureSocketDesc secureDesc;
  secureDesc.m_privateKeyPEM = "..."
  secureDesc.m_certificatePEM = "..."
  secureDesc.m_certificateAuthorityPEM = "..."

// Create an instance of SecureSocketDriver that passes in the instance of
  // SecureSocketDesc.
  m_secureDriver = new GridMate::SecureSocketDriver(secureDesc);

// Before hosting or joining a GridMate session, set the CarrierDesc::m_driver
  // property to the instance of SecureSocketDriver.
  carrierDesc.m_driver = m_secureDriver;

// ...
}

// At the end of the GridMate session, delete the SecureSocketDriver instance in
  // the OnSessionDelete event.
void MyClass::OnSessionDelete(GridMate::GridSession* session) {
  // ...

delete m_secureDriver;
  m_secureDriver = nullptr;

// ...
}
```

### How To Generate a Private Key and Public Certificate

The `openssl req` command can produce a self-signed certificate from OpenSSL, as the example below shows.

```
dev/Code/SDKs/OpenSSL/bin/openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes
```

The arguments break down as follows.
+ `-x509` – Selects the certificate format.
+ `-newkey` – Picks the key type; here an RSA key of 2048 bits gets created.
+ `-keyout` – Names the key PEM file to be produced.
+ `-out` – Names the cert PEM file to be produced.

Once run, the command asks for the extra user input it needs to build the certificate.

## Using Encryption

### Using Encryption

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
+ [Limitations](#network-encryption-intro-limitations)
+ [Implementation Support](#network-encryption-intro-implementation-support)
+ [Cipher](#network-encryption-intro-cipher)
+ [Building with Encryption](network-encryption-building.md)
+ [Enabling Encryption](network-encryption-enabling.md)

## Troubleshooting Amazon GameLift integration

### Troubleshooting Amazon GameLift integration

Lean on the information below to diagnose and resolve the common problems you may run into while working with Amazon GameLift.

**Topics**
+ [Fleets failing to go active](#gamelift-troubleshooting-fleet-not-going-active)
+ [Clients unable to connect](#gamelift-troubleshooting-clients-unable-to-connect)
+ [Additional information](#gamelift-troubleshooting-additional-information)

### Fleets failing to go active

Start by signing in to the Amazon GameLift console and reviewing the fleet's events for more detail on what went wrong. From there you can inspect the install script's output and learn more about where GameLift is running into trouble.

**Missing dependencies**
A process that fails at launch most likely points to dependencies you didn't package or install for the server. On Windows that usually means absent dynamic link libraries (DLLs). Check the following:
+ Check your `install.bat` or `install.sh` output. Ensure that the script installed what was required to run on GameLift.
**Note**
For Windows fleets, debug builds of the dedicated server will fail on launch, since they require debug Visual Studio Redistributables which Lumberyard cannot provide. Consider using profile builds instead on GameLift.
**Note**
For Linux fleets, look at the `MultiplayerSample_CreateGameLiftPackage.sh` script to see how to generate an `install.sh` for use on Amazon Linux 2.
+ Remote into the fleet and ensure that the `bootstrap.cfg` is correct. Many failures can be caused by a misconfigured bootstrap. Try manually running the process to discover what might be missing on launch.
+ If you are using Windows to prepare packages for Linux development, ensure that the box marked **Setup for Linux Dedicated Server** is selected in the Setup Assistant, otherwise GameLift integration files can be missing. This is a requirement for using `MultiplayerSample_LinuxPacker.bat`, for example.

**Crashing process**
When your process crashes, remote into the fleet and read the server logs to track down what caused it. Lumberyard logs to either `C:\Game\user\log` (Windows) or `/local/game/user/log` (Linux).

**Not responding to GameLift callbacks**
Make sure your process answers GameLift's callbacks, the health check callback above all. If it isn't responding, confirm your Amazon EC2 instance isn't CPU-bound or memory-bound, either of which can leave the server unstable or sluggish. Try lowering the number of concurrent servers per instance, or move to a larger EC2 instance.

### Clients unable to connect

When your clients can't reach the server, check these configurations:
+ Ensure that the expected server fleet port(s) are open in Amazon GameLift. This can be checked from the fleet console and the CLI.
+ Ensure that your server is listening on the port reported to GameLift via the `ProcessParameters` object passed to `ProcessReady()`.
+ Ensure that your clients do not have the `sv_port` cvar set to something unexpected. We recommend that you leave this at the ephemeral port.
+ If you are using **MultiplayerSample** as a basis for your fleets, verify that the server and client have the same self-signed certificate. You must use a consistent certificate across clients and server fleets. For more information about self-signed certificates, see [About Self-Signed Certificates in the Multiplayer Sample](sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-self-signed-certificates).
+ Verify that `gm_netsec_enable` is consistent between your clients and fleets. It is on by default for the dedicated server, but you can turn it off by passing `+gm_netsec_enable 0` in the startup params.

### Additional information

For more troubleshooting tips and information, see the topics below:
+ [Debug GameLift fleet issues]
+ [Accessing GameLift fleet instances remotely]
+ [Testing your GameLift integration]
+ [Multiplayer Sample troubleshooting](sample-project-multiplayer-enhanced.md#sample-project-multiplayer-enhanced-troubleshooting)

## Using Amazon GameLift

### Using Amazon GameLift

Through Amazon GameLift, Lumberyard supports running dedicated servers in the cloud. As a managed AWS service, GameLift handles deploying, running, and scaling multiplayer games of the session-based kind. Built atop AWS's highly available cloud infrastructure, it lets you scale high-performance game servers up and down fast to track player demand — with no extra engineering effort or upfront cost. What once took thousands of hours to build a multiplayer backend now takes only minutes.

There are two ways to bring GameLift into your project:
+ Turn on the [GameLift Gem](gems-system-gem-gamelift.md) in your project. Lumberyard's built-in Amazon GameLift integration makes GameLift easier to use.
+ Turn on the Lumberyard [Multiplayer Gem](gems-system-gem-multiplayer.md) in your project (it depends on the GameLift Gem).

To learn how to configure GameLift for the multiplayer sample, see [Configuring the Multiplayer Sample for Amazon GameLift](network-multiplayer-gs-gamelift.md). For background, see [Add modular features and assets with Gems](gems-system-gems.md). And for more about GameLift itself, see [Amazon GameLift].

### Additional Links
+ [Amazon GameLift - Creating game sessions and connecting (video)]
+ [Amazon GameLift Developer Guide]
+ [Amazon GameLift API Reference]
