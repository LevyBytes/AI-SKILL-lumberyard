# The Multiplayer Lobby Component: GameLift Lobby Description

<a id="source-gamelift-lobby-description"></a>

A sample GameLift lobby and its parts appear in the image below.

Illustration: Sample GameLift lobby create window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-multiplayer-lobby-component.md)).

1. **Return** – Leaves the current lobby and goes back to the `SessionService` selection screen.

1. **Create Server / Join Server / FlexMatch** – Radio buttons that flip the details window to match the one selected. (Current selection = Create Server).

1. Use these text boxes to configure sessions:
   + **ServerName** – Sets the name shown in the session list once `GridSession` instances are searched for and the created `GridSession` comes back.
   + **Map Name** – Names the map to load when the `GridSession` is created successfully.

1. Need to fill only one of the below:
   + **Queue Name** – Queue to use to create the server game session (First priority).
   + **Fleet Id** – Fleet id to use to create the server game session (Second priority).
   + **Alias Id** – Alias id to use to create the server game session (Second priority).

1. **Create Server** – Tries to stand up a `GameLiftSession` in the chosen GameLift fleet or queue.

Illustration: Sample GameLift lobby join window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-multiplayer-lobby-component.md)).

1. Need to fill only one of the below:
   + **Queue Name** – Queue to use to join a server game session (First priority).
   + **Fleet Id** – Fleet id to use to join a server game session (Second priority).
   + **Alias Id** – Alias id to use to join a server game session (Second priority).

1. **SessionList** – Fills with the server results of a successful `GridSearch`. It shows every available session, each session's name, and how many players are in each.

1. **Refresh** – Searches for available game sessions by queue, fleet, or alias. Shows the results as a list in the session list.

1. **Join** – Tries to join whichever session is selected in the list. Any error pops up a message. With no `GridSession` selected, the option is greyed out.

Illustration: Sample GameLift lobby FlexMatch matchmaking window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-multiplayer-lobby-component.md)).

1. **Config Name** – Matchmaking configuration to use to start GameLift matchmaking.

1. **Start Matchmaking** – Calls the GameLift service to try placing the player into an available game session according to the matchmaking config. When it works, the player joins that session.



Prerequisites: [owning section or bus context](supported-session-services.md).
