# Using GridHub: Viewing and Configuring GridHub, Troubleshooting GridHub

<a id="source-viewing-and-configuring-gridhub"></a> <a id="source-troubleshooting-gridhub"></a>

Starting `Profiler.exe` or `LuaIDE.exe` brings up GridHub on its own, shown as a globe icon down in the Windows taskbar.

**To view and configure GridHub**

1. Down in the Windows taskbar, right-click the globe icon and pick **Show**:
![Click Show]

GridHub's window holds a configuration bar, a connections pane, and a pane where log messages appear:
![GridHub window]

1. The configuration toolbar lets you inspect or adjust GridHub's configuration:
![GridHub configuration toolbar]

Here's what the toolbar options do:

**Session port** – Sets the port GridHub uses to listen for discovery requests.

**Connection slots** – Sets the ceiling on how many applications can stay connected to GridHub at once.

**Hub name** – Your hub's name, which defaults to the local computer's name.
**Note**
A hub's name must match the neighborhood name that `TargetManagementComponent` connects to.

**Enable Disconnection Detection** – Sets whether the GridHub connection is dropped once the source stops responding.

**Add to Windows startup folder** – Sets whether GridHub launches by itself when Windows boots.

**Log activity** – Begins or halts logging.

**Start/Stop** – Begins or halts GridHub. While GridHub is off, no connections get discovered or kept alive.

1. Once both GridHub and your target application are running, that target application shows up in GridHub's **Connections** list:
![GridHub connections list]

Here's what each column in the **Connections** list tells you:

**ID** – The connected application's identifier.

**Name** – What the connected application is called.

**Connection** **ID** – The identifier given to the link between GridHub and the application.

**IsHost** – Marks whether this connection acts as the host.

**IsLocal** – Marks whether this connection is a local one.

**IsReady** – Marks whether the application can take on additional connections.

1. Turn to the **Output** window to watch the log messages GridHub produces while it handles connections:
![GridHub log messages]

Shutting down GridHub also tears down every connection it had set up.

### Troubleshooting GridHub

When GridHub gives you trouble, run through these checks:
+ Confirm the neighborhood name in `TargetManagerComponent` matches the one set in GridHub.
+ Confirm the port GridHub listens on is the same port given to `TargetManagementComponent`.
+ Confirm every application is running on one computer. GridHub's socket binds to the loopback address `127.0.0.1`.


Prerequisites: [owning section or bus context](registering-an-application-in-grid-hub.md).
