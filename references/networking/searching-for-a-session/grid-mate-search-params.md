# Searching for a Session: Searching for a Session, GridMate::SearchParams, GridMate::LANSearchParams, Search Results, Events

<a id="source-searching-for-a-session"></a> <a id="source-searching-for-a-session-1"></a> <a id="source-gridmatesearchparams"></a> <a id="source-gridmatelansearchparams"></a> <a id="source-search-results"></a> <a id="source-events-2"></a>

Searching for a session means calling `GridMate::StartGridSearch()` after the session service is running. You provide the session settings and configuration in the `GridMate::SearchParams`, which serves as a base class for particular implementations of `GridMate::SessionService`.

****

| Implementation of `GridMate::SessionService` | Implementation of `GridMate::SearchParams` |
| --- | --- |
| GridMate::LANSessionService | GridMate::LANSearchParams |

### GridMate::SearchParams

`GridMate::SearchParams` supports the parameters listed in the table below.

****

| Parameter | Required | Default |
| --- | --- | --- |
| m_localMember | Yes |  |
| m_maxSessions | No | 8 |
| m_timeOutMs | No | 2000 |
| m_version | No | 1 |

### GridMate::LANSearchParams

These extra parameters come with `GridMate::LANSessionParams`.

****

| Parameter | Required | Default | Description |
| --- | --- | --- | --- |
| m_serverAddress | No | Empty | The address of a server to search for. If empty, a broadcast address is used. |
| m_serverPort | Yes |  | The port that game servers monitor for searches. |
| m_broadcastFrequencyMs | No | 1000 | The interval, in milliseconds, between search broadcast requests. |

### Search Results

Finishing a search triggers the `OnGridSearchComplete()` event, and you find the results inside the `GridMate::GridSearch` argument.

An array of search results lives inside `GridMate::GridSearch`.

For the array's length, call `GridMate::GridSearch::NumResults()`.

For a single result, call `GridMate::GridSearch::GetResult()`.

More about the session — for instance, how many player slots are in use versus free — is carried in the `GridMate::SearchInfo` object, which you can feed into [Joining a Session](../joining-a-session.md).

### Events

The GridMate session search events appear in the table below.

****

| Event | Description |
| --- | --- |
| OnGridSearchStart | A grid search has started. |
| OnGridSearchComplete | A grid search has finished and contains the results. |
