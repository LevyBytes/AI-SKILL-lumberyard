# Joining a Session: Joining a Session, Events, Example

<a id="source-joining-a-session"></a> <a id="source-joining-a-session-1"></a> <a id="source-events-1"></a> <a id="source-example"></a>

There are two routes to joining a session:
+ [Searching for a Session](searching-for-a-session/grid-mate-search-params.md) and then passing a `GridMate::SearchInfo` object pulled from the results.
+ Going straight into an existing game session with a `GridMate::SessionIdIffo` object.

Whichever route you take, you join with one of the overloaded `IGridMate::JoinSession()` functions once the session service has started.

**Note**
At present, the `GridMate::JoinParams` argument supports no parameters.

### Events

The GridMate session join events appear in the table below.

****

| **Event** | **Description** |
| --- | --- |
| OnSessionJoined | The client has been successfully added to the session. |
| OnMemberJoined | A player has joined the session. |
| OnMemberLeaving | A player has left the session. |

### Example

Here a session located by a previous session search is joined.

```
void MyClass::OnGridSearchComplete(const GridMate::GridSearch* search)
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

    if(gridMate)
    {
        if(search->GetNumResults() > 0)
        {
            GridMate::Session* session = gridMate->JoinSession(search->GetResult(0), GridMate::JoinParams(), GridMate::CarrierDesc());
        }
    }
}

void MyClass::OnSessionJoined(GridMate::GridSession* session)
{
    // Joined the session successfully
}
```
