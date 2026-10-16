# Sessions: Sessions

<a id="source-sessions"></a> <a id="source-sessions-1"></a>

Session connectivity and management come from the GridMate session service. It works with both hub-and-spoke (client/server) topologies and P2P full-mesh topologies.

A single GridMate instance can also run more than one session at once. Since each session brings up its own carrier and replica manager instances, sessions never interact with one another. When GridMate runs in P2P mode, its sessions support host migration.

**Topics**
+ [Starting and Stopping the Session Service](starting-and-stopping-the-session-service/starting-a-session-service.md)
+ [Hosting a Session](hosting-a-session.md)
+ [Searching for a Session](searching-for-a-session/grid-mate-search-params.md)
+ [Joining a Session](joining-a-session.md)
+ [Reacting to Session Events](reacting-to-session-events.md)
