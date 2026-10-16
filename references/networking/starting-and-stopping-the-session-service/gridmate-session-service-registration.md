# Starting and Stopping the Session Service: Starting and Stopping with GridMate::RegisterService() and GridMate::UnregisterService()

<a id="source-starting-and-stopping-with-gridmateregisterservice-and-gridmateunregisterservice"></a>

This example relies on `GridMate::RegisterService()` together with `GridMate::UnregisterService()`.

```
GridMate::SessionService* MyClass::StartSessionService()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();
    GridMate::SessionService* sessionService = nullptr;

    if(gridMate)
    {
        GridMate::SessionServiceDesc desc;
        sessionService = aznew GridMate::LANSessionService(desc);
        gridMate->RegisterService(sessionService);
    }

    return sessionService;
}

void MyClass::StopSessionService(GridMate::SessionService* sessionService)
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

    if(gridMate)
    {
        // Unregister the session service and free the session service pointer.
        gridMate->UnregisterService(sessionService);
    }
}
```


Prerequisites: [owning command, object or section context](starting-a-session-service.md).
