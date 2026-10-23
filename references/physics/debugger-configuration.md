# Debugger Configuration: Debugger Configuration

<a id="source-debugger-configuration"></a> <a id="source-debugger-configuration-1"></a>

The **PhysX Configuration** tool lets you set how Lumberyard talks to the PhysX Visual Debugger (PVD). PVD is a separate third-party program that captures the PhysX data coming out of Lumberyard Editor. Replaying that capture lets you observe how your physics effects play out.

NVIDIA's [PhysX Visual Debugger (PVD)] documentation has additional detail.

**To configure the PhysX Visual Debugger**

1. Begin by grabbing the PVD from the [download] page.
**Note**
Downloading the PVD requires an NVIDIA account. Lacking one, walk through the account-creation flow and then sign in.

1. Work through the installer's prompts.

1. With the program installed, launch the PVD. It needs to be open for any data to be recorded out of Lumberyard Editor.

1. Inside Lumberyard Editor, load an existing level or build one containing entities that carry PhysX components. As one example, set up a dynamic entity that drops. See [Creating a Dynamic PhysX Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md#example-creating-dynamic-game-entity) for the details.

1. From Lumberyard Editor, choose **Tools**, **PhysX Configuration**.

1. Select the **Debugger** tab.

1. The settings available to you are below.
Illustration: PhysX Visual Debugger settings. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-debugger.md)).

| Setting | Description |
| --- | --- |
| **PVD Host** | IP address of the PVD host; defaults to `127.0.0.1` (localhost). |
| **PVD Port** | Port the PVD listens on; defaults to `5425`. |
| **PVD Timeout** | Seconds allowed for connecting to the PVD; defaults to `10`. |
| **PVD Transport Type** | Where scene data goes: **Network** streams all scene information to the debugger over TCP/IP, and **File** writes it to a file the debugger can load offline. Defaults to **Network**. |
| **PVD Auto Connect** | Reconnects Lumberyard Editor to the PhysX Visual Debugger automatically: **Disabled**, **Editor** or **Game**. Requires the PhysX Debug gem. |
| **PVD Reconnect** | Reconnects when you switch between editor and gameplay mode; on by default and best left on. When cleared, the PhysX Visual Debugger keeps recording, which can cost performance. Requires the PhysX Debug gem. |

1. To confirm PVD is talking to Lumberyard, set **PVD Auto Connect** to either **Game** or **Editor**, then switch into gameplay or editor mode. Based on your choice, the console prints the message below.

```
   (PhysX) - Successfully connected to the PhysX Visual Debugger (PVD).
```

1. Bring up the PhysX Visual Debugger to inspect what was recorded.
**Example**
Illustration: Review the recorded data from Lumberyard Editor in the PhysX Visual Debugger. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-debugger.md)).

1. Connecting to or dropping the PVD by hand is also possible through these console variable commands.

```
physx_PvdConnect
```

```
physx_PvdDisconnect
```

See [Debugging PhysX](debugging-phys-x/phys-x-debug-console-variables.md) for further information.
