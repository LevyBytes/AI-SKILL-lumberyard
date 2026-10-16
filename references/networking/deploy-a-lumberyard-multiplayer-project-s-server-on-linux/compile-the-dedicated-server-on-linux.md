# Deploy a Lumberyard multiplayer project's server on Linux: Compile the dedicated server on Linux

<a id="source-compile-the-dedicated-server-on-linux"></a>

1.  Once the packaged assets and source have landed on your Linux host, unpack them so you can build the dedicated server.

```
   cd your_upload_path
   tar -xvf YYYY-MM-DD_HH-mm-ss.tar
```
**Note**
Should you have compressed your archive earlier, supply `tar` with a decompression flag:
Compressed with **LZMA**: **tar -xJvf *YYYY-MM-`DD_HH`-mm-ss*.tar.xz**
Compressed with **bzip2**: **tar -xyvf *YYYY-MM-`DD_HH`-mm-ss*.tar.bz2**
Compressed with **gzip**: **tar -xzvf *YYYY-MM-`DD_HH`-mm-ss*.tar.gz**

1. With the archive extracted, switch to the project's `dev` directory:

```
   cd MultiplayerSample/dev
```

1. Confirm the right dependencies are present on your Linux host and bring them up to date if necessary:

```
   sudo ./Tools/LmbrSetup/Linux/setup.sh
```

As it prepares your environment, this script may ask you to approve adding a package repository (PPA) or installing a package. To automate server setup, edit the script so no user prompts remain.

1. Set up the Lumberyard build environment shipped as part of the distribution:

```
   ./lmbr_waf.sh configure --3rdpartypath absolute_path_to_unarchive_location/MultiplayerSample/3rdParty \
       --bootstrap-tool-param "--enablecapability compileengine --enablecapability compilegame" \
       --update-settings True
```

1. Open the `MultiplayerSample_pc_Paks_Dedicated/system_linux_pc.cfg` file and set `log_RemoteConsoleAllowedAddresses` to a comma-separated list of the IP addresses your Windows clients will connect from.

1. (For non-release builds only) Build the builder assistant tool binaries.

```
   ./lmbr_waf.sh --3rdpartypath absolute_path_to_unarchive_location/3rdParty/ build_linux_x64_profile -p host_tools
```

1.  Build the dedicated server:

```
   ./lmbr_waf.sh --3rdpartypath absolute_path_to_unarchive_location/MultiplayerSample/3rdParty \
       build_linux_x64_profile_dedicated -p game_and_engine
```
**Note**
For a different build flavor, such as debug or release, swap *profile* for the build type you want. The full set of Linux server build types is listed in Waf Commands and Options.


Prerequisites: [owning command, object or section context](bundle-the-assets-and-source-on-windows.md).
