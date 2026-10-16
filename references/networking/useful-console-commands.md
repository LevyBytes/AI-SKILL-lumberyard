# Useful Console Commands

<a id="source-useful-console-commands-creating-dedicated-servers-using-delta-compression-in-lumberyard-networking-building-with-encryption-"></a> <a id="source-overview"></a> <a id="source-useful-console-commands"></a> <a id="source-useful-console-commands-1"></a>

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
