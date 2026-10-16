# The Multiplayer Lobby Component: The Multiplayer Lobby Component, Supported Session Services, Configuration Settings, LAN Lobby Description

<a id="source-the-multiplayer-lobby-component"></a> <a id="source-the-multiplayer-lobby-component-1"></a> <a id="source-supported-session-services"></a> <a id="source-configuration-settings"></a> <a id="source-lan-lobby-description"></a>

Lumberyard's component entity system gives you a self-contained lobby: attach the `MultiplayerLobbyComponent` to a component entity in a scene. That basic lobby can handle the following:
+ Search for an active game session
+ Create a visual list of game sessions
+ Join a particular game session
+ Create a game session
+ Name a game session
+ Determine the map to load into
+ Report errors

### Supported Session Services

Every one of Lumberyard's session services works with the `MultiplayerLobbyComponent`, `LANSessionService` and `GameLiftSessionService` included.

### Configuration Settings

The `MultiplayerLobbyComponent` exposes configuration settings for tailoring the hosted sessions it spins up.

****

| Setting | Description |
| --- | --- |
| Max Players | How many players at most may join the session. |
| Port | Which port the game session runs on. |
| Enable Disconnect Detection | Switches disconnect detection on. A player whose connection misses the host's inquiries within the timeout window gets dropped from the session. |
| Timeout | How long, in milliseconds, a client has to answer the host's inquiries before being dropped, when disconnect detection is on. |
| Default Map | What the display's Map field starts out as. |
| Default Server Name | What the display's Server Name field starts out as. |
| Default Matchmaking Config | What the Matchmaking Config for GameLift starts out as. |

**Note**
Setting up encryption isn't this component's job, but it will use encryption when that's already turned on. So if you want encryption with the component, get encryption configured beforehand.

### LAN Lobby Description

A sample LAN lobby and its parts appear in the image below.

Illustration: Sample lobby displaying a server result ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-multiplayer-lobby-component.md)).

1. **Return** – Leaves the current lobby and goes back to the `SessionService` selection screen.

1. **Session List** – Fills with the server results of a successful `GridSearch`. It shows every available session, each session's name, and how many players are in each.

1. **Refresh** –Runs a `GridSearch` against the chosen `SessionService` and lists what comes back in the session list.

1. **Join** – Tries to join whichever session is selected in the list. Any error pops up a message. With no `GridSession` selected, the option is greyed out.

1. **Create a Server** – These text boxes are where you set up sessions.
   + **Server Name** – Sets the name shown in the session list once `GridSession` instances are searched for and the created `GridSession` comes back.
   + **Map** – Names the map to load when the `GridSession` is created successfully.

1. **Create Server** – Tries to stand up a `GridSession` in the chosen `SessionService`.
