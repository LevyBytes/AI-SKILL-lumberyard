# Network Session Service Event Descriptions: Network Session Service Event Descriptions

<a id="source-network-session-service-event-descriptions"></a> <a id="source-network-session-service-event-descriptions-1"></a>

What each session event does is described below.

**`virtual void OnSessionServiceReady()`**
Fires once the session service is set to start handling sessions.

**`virtual void OnGridSearchStart(GridSearch* gridSearch)`**
Fires at the moment a grid search gets under way.

**`virtual void OnGridSearchComplete(GridSearch* gridSearch)`**
Lets the title know that a game search query has finished.

**`virtual void OnGridSearchRelease(GridSearch* gridSearch)`**
Fires when a grid search is released (deleted). After this event, holding onto the grid pointer is no longer safe.

**`virtual void OnMemberJoined(GridSession* session, GridMember* member)`**
Lets the title know that a fresh member has joined the game session.

**`virtual void OnMemberLeaving(GridSession* session, GridMember* member)`**
Lets the title know that a member is on the way out of the game session.
Once the callback returns, the member pointer is no longer valid.

**`virtual void OnMemberKicked(GridSession* session, GridMember* member)`**
Fires when a host chooses to kick a member. When that member actually leaves, an `OnMemberLeaving` event follows.

**`virtual void OnSessionCreated(GridSession* session)`**
Fires once a session has been created. From this callback onward, reaching session features is safe. As long as the client waits for the `OnSessionJoined` event, the host session is fully operational.

**`virtual void OnSessionJoined(GridSession* session)`**
Invoked on client machines to signal that the session was joined without error.

**`virtual void OnSessionDelete(GridSession* session)`**
Lets the title know that a session is about to be shut down.
Once the callback returns, the session pointer is no longer valid.

**`virtual void OnSessionError(GridSession* session, const string& errorMsg )`**
Invoked when a session error happens.

**`virtual void OnSessionStart(GridSession* session)`**
Invoked when the game (match) gets going.

**`virtual void OnSessionEnd(GridSession* session)`**
Invoked when the game (match) is over.

**`virtual void OnMigrationStart(GridSession* session)`**
Invoked when host migration kicks off.

**`virtual void OnMigrationElectHost(GridSession* session,GridMember*& newHost)`**
Invoked so the user can pick a member to become the new Host.
The value is disregarded if it is null, if it names the current host, or if the member's connection ID is invalid.

**`virtual void OnMigrationEnd(GridSession* session,GridMember* newHost)`**
Invoked once host migration has finished.

**`virtual void OnWriteStatistics(GridSession* session, GridMember* member, StatisticsData& data)`**
Invoked at the final chance to record statistics data for a session member.
