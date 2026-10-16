# Configuring the Multiplayer Sample for Amazon GameLift: Create an Amazon GameLift Package, Secured Connection (Not Amazon GameLift Specific)

<a id="source-create-an-amazon-gamelift-package"></a> <a id="source-secured-connection-not-amazon-gamelift-specific"></a>

Building an Amazon GameLift package takes the following steps.

**To create a Amazon GameLift package**

1. Ahead of creating an Amazon GameLift package, do the following:
   + Compile game assets
   + Build the Lumberyard executable

1. Run the commands below to build the Amazon GameLift package:

```
   mkdir GameLiftPackageWindows
```

```
   cp -r MultiplayerSample_pc_Paks_Dedicated/* GameLiftPackageWindows/
```

```
   cp -r Bin64vc141.Dedicated/* GameLiftPackageWindows/
```

1. Copy the matching Visual Studio redistributable into the `GameLiftPackageWindows` folder.

1. Confirm the dedicated server launches from the `GameLiftPackageWindows` folder.

1. Upload the build and stand up a fleet from the Amazon GameLift console. For more information, see [Uploading Your Game to Amazon GameLift].

### Secured Connection (Not Amazon GameLift Specific)

To establish a secured connection, Amazon GameLift uses the OpenSSL-based secure socket driver. That secure socket driver can verify the client rather than the server, though.

To switch on a secured connection, edit the `game.cfg` file as follows:

```
gm_netsec_enable = 1
```

When client verification is wanted, edit the `game.cfg` file as follows:

```
gm_netsec_verify_client = 1
```

**Note**
By default, the certificate and private key load from the `multiplayersample.cert.pem` file (shared between the certificate and CA root) and from the `multiplayersample.key.pem` file. To point at different files, use the `gm_netsec_certificate` and `gm_netsec_private_key` CVARs.


Prerequisites: [owning command, object or section context](server-side-configuration.md).
