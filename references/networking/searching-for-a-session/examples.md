# Searching for a Session: Examples

<a id="source-examples-1"></a>

The next example hunts for every session that's available. It presumes GridMate is initialized, a session service is registered, and the `MyClass` class is listening for session events.

```
void MyClass::StartSearch()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::LANSearchParams params;
        params.m_serverPort = 20000;
        params.m_localMember = gridMate->GetOnlineService()->GetUser();
        gridMate->StartGridSearch(&params);
    }
}

void MyClass::OnGridSearchComplete(GridMate::GridSearch* search)
{
    if(search->GetNumResults() > 0)
    {
        // Found sessions that match the specified criteria
    }
}
```


Prerequisites: [owning command, object or section context](grid-mate-search-params.md).
