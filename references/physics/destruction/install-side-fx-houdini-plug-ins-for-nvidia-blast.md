# Install SideFX Houdini plug\-ins for NVIDIA Blast

<a id="source-install-sidefx-houdini-plug-ins-for-nvidia-blast"></a> <a id="source-install-sidefx-houdini-plug-ins-for-nvidia-blast-1"></a> <a id="source-install-nvidia-blast-plug-ins"></a> <a id="source-enable-the-blast-tool-shelf"></a>

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

Building NVIDIA Blast assets requires you to install a collection of plug-ins and Houdini Digital Assets for SideFX Houdini.

**Note**
Creating assets with NVIDIA Blast for Lumberyard calls for a SideFX Houdini commercial or indie license; an apprentice license won't do. See [SideFX's home page] for more about Houdini.
Houdini 18.0 is required by the precompiled Houdini plug-ins that come with the **NVIDIA Blast** gem.

**Contents**
+ [Install NVIDIA Blast plug-ins](install-side-fx-houdini-plug-ins-for-nvidia-blast.md)
+ [Enable the Blast tool shelf](install-side-fx-houdini-plug-ins-for-nvidia-blast.md)

### Install NVIDIA Blast plug-ins

**To install plug-ins**

1. Run `install_plugin.bat` out of the `houdini` directory at `lumberyard_installation\dev\Gems\Blast\houdini`.

1. When prompted, give the installer script administrator privileges.

The plug-ins get installed across various directories under `C:\Users\user_name\Documents\houdini18.0\`.

1. To confirm the install worked, look for the files below in your Houdini user directory.

These three files belong in the `C:\Users\user_name\Documents\houdini18.0\otls` directory:
   + `blastExport.hda`
   + `fractureHierarchy.hda`
   + `fractureSingle.hda`

These three files belong in the `C:\Users\user_name\Documents\houdini18.0\toolbar` directory:
   + `default.shelf`
   + `Fracture.shelf`
   + `shelf_tool_assets.json`

These five files belong in the `C:\Users\user_name\Documents\houdini18.0\dso` directory:
   + `BlastExportPlugin.dll`
   + `BlastExportPlugin.exp`
   + `BlastExportPlugin.ilk`
   + `BlastExportPlugin.lib`
   + `BlastExportPlugin.pdb`

The `C:\Users\user_name\Documents\houdini18.0\dependencies` directory holds eleven `NvBlast*.dll` files plus four `PhysX*.dll` files.

1. Check that the installation script appended your `houdini` user directory to the Windows **PATH** environment variable:

`C:\Users\user_name\Documents\houdini18.0\`

**Note**
Should Houdini already be running when you install the NVIDIA Blast tools for Houdini, restart it so the changes take hold.

**Important**
On some Houdini installs, the Houdini user directory ends up at `C:\Users\user_name\houdini18.0\` instead of inside `Documents`. If Houdini fails to load the NVIDIA Blast tools, check whether a user directory exists at `C:\Users\user_name\houdini18.0\`. When that directory is present and holds Houdini files such as `dso.cache`, move the files listed above into `C:\Users\user_name\houdini18.0\` and add `C:\Users\user_name\houdini18.0\` to the **PATH** environment variable.

### Enable the Blast tool shelf

A tool shelf comes with the NVIDIA Blast installation for Houdini, and enabling it speeds up authoring assets for NVIDIA Blast.

**To enable the Blast tool shelf**

1. In Houdini, pick the **+** button on the far right of the **Toolbar**.

1. Off the list, pick **Shelves** to reveal the **Shelf list**.

1. Off the **Shelf list**, pick **Fracture tools for Blast** to drop the shelf onto the **Toolbar**.
