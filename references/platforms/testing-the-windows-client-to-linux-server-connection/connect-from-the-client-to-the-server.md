# Testing the Windows Client to Linux Server Connection: Connect from the client to the server

<a id="source-connect-from-the-client-to-the-server"></a>

Launch the game client and join the multiplayer session.

1. Edit the `lumberyard_install_dir\dev\bootstrap.cfg` file and set `connect_to_remote` to `1`.

```
   connect_to_remote=1
```

1. Launch the client.
   + For Visual Studio 2017: `lumberyard_install_dir\dev\Bin64vc141\`
   + For Visual Studio 2019: `lumberyard_install_dir\dev\Bin64vc142\`

1. In the client, hit the ``` (grave) key to bring up the console and type the command `mpjoin server_ip_address.`

A successful connection to the game server leaves a game session running in your client. Run other clients through these same steps to keep testing with several players at once!


Prerequisites: [owning command, object or section context](prerequisites.md).
