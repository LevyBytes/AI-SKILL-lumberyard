# GameLift Gem

<a id="source-gamelift-gem-gamestate-gem-gamestate-samples-gem-hmd-framework-gem-"></a> <a id="source-overview"></a> <a id="source-gamelift-gem"></a> <a id="source-gamelift-gem-1"></a> <a id="source-getting-started"></a> <a id="source-implementation"></a> <a id="source-sample-code"></a>

Amazon GameLift is the AWS offering for hosting, running, and scaling session-based multiplayer titles. It lets you spin high-performance game servers up or down on demand to track player counts, with no extra engineering work or money committed in advance.

By extending Lumberyard's networking layer (GridMate) over GameLift's server and client APIs, the GameLift Gem gives you a framework for using GameLift resources.

### Getting Started

Tapping the Amazon GameLift service from a Lumberyard project is as easy as switching on the GameLift Gem in Project Configurator.

It pays to get comfortable with the GameLift concepts laid out in the [Amazon GameLift Developer Guide]. Before your game can run on GameLift, resources such as a fleet, queue, matchmaking rule, and config have to be stood up first. The [GameLift CLI] covers the specifics.

### Implementation

Both server and client code ship with the GameLift Gem. The server portion talks to the GameLift server SDK; the client portion talks to the GameLift client out of the AWS native SDK.

On the server, the gem's job is to bring the server process online — it spins up the GameLift server SDK and then runs game sessions that clients can connect into. Under a custom matchmaking backfill setup, the server additionally takes charge of opening and cancelling backfill requests.

The gem's client side lets you build, look up, join, and matchmake into GameLift game sessions. GameLift's FlexMatch system drives the matchmaking. Clients may create, search, and join sessions straight on GameLift fleets, or go through preconfigured GameLift queues. When matchmaking, a client can lean on a preconfigured matchmaking configuration to make or join a session.

The gem exposes `GameLiftServerService` on the server and `GameLiftClientService` on the client. Dropping the GameLift Gem into your game project produces the following chain of events:
+ The `GameLiftServerService` is launched by the server, which then waits on events handed to it by the GameLift Server SDK.
+ The `GameLiftClientService` is launched by the client, which fires a `GameLiftSessionRequest` or `GameLiftGameSessionPlacementRequest` and then looks up and joins sessions by fleet ID or queue name. That client service can likewise create or join sessions via FlexMatch matchmaking.

The workflow diagrams below trace these events.

**GameLift client-server communication workflow using fleet or queues to create a game session.**

Illustration: GameLift client-server communication workflow using fleet or queues to create a game session. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-gamelift.md)).

**GameLift client-server communication workflow using FlexMatch, with automatic or custom backfill.**

Illustration: GameLift client-server communication workflow using FlexMatch, with automatic or custom backfill. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-gamelift.md)).

### Sample Code

Mirroring the workflow drawn above, the GameLift code here splits into a server-side half and a client-side half. None of it compiles unless both `BUILD_GAMELIFT_SERVER` and `BUILD_GAMELIFT_CLIENT` are defined.
