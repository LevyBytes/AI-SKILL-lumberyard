# Deploy a Lumberyard multiplayer project's server on Linux

<a id="source-deploy-a-lumberyard-multiplayer-projects-server-on-linux"></a> <a id="source-deploy-a-lumberyard-multiplayer-projects-server-on-linux-1"></a> <a id="source-bundle-the-assets-and-source-on-windows"></a>

****

| --- |
| This feature is in preview release and is subject to change. |

Getting your Lumberyard project's server out to Linux begins on a Windows 10 machine, where you run the first build to produce the client executable plus the assets the server relies on. With that build done, gather the assets and code together for distribution, building, and hosting on your Linux server. The walkthrough here takes you through running the Windows 10 client build, moving the files over to your Linux host, and finally building the Linux server application.

At present Ubuntu 18.04 LTS is the sole officially supported Linux distribution. Confirm that your Linux host is on the right one by running the **lsb_release -a** command; output containing `Ubuntu 18.04` means you're set.

The steps here describe building the **MultiplayerSample** project bundled with Lumberyard. For your own project, adjust the scripts this topic references so they point at your project's name and contents instead.

### Bundle the assets and source on Windows

Standing up a Linux server for your project starts by building the assets on Windows and packaging them so they can be shipped to the server. Because that package carries every piece of source code and tooling needed to make a server build, there's no need to install Lumberyard on the Linux host.

**To package the assets and source on Windows**

1. Open a console and move into the `lumberyard_install\dev` directory.

1. Open `bootstrap.cfg` and set `sys_game_folder` to `MultiplayerSample`.

```
   sys_game_folder=MultiplayerSample
```

1.  Build the project's assets for the multiplayer server.

```
   BuildMultiplayerSample_Paks_PC_dedicated.bat
```

1.  Combine the packaged assets into one tape-archive (`.tar`) file to ship to a Linux host. Python is needed for this and ships with Lumberyard:

```
   Tools\Python\version\windows\python.exe Tools\LmbrSetup\Linux\archiver.py
```

The tool names its output from the current timestamp, writing it to `BinTemp\unix_archives\YYYY-MM-DD_HH-mm-ss.tar`
**Note**
The archive is uncompressed and rather large. Consider compressing it with LZMA, bzip2, or gzip before you send it off to a remote Linux host.

1.  Move the resulting archive across to your Linux host. SFTP, SCP, or whatever method you'd normally reach for all work. To copy to an Amazon EC2 instance over SCP, see Transfer files to your Linux instance using WinSCP.

On Windows 10, the Windows Subsystem for Linux (WSL) is an option for trying out a deployment. Microsoft's guides on installing WSL and initializing a distribution will get WSL ready. You can reach the file straight from the WSL mount points that map your Windows drives, which show up inside a WSL terminal under `/mnt/drive_letter`. So the dedicated server doesn't run slowly under WSL, copy the archive into WSL's own file system first.
