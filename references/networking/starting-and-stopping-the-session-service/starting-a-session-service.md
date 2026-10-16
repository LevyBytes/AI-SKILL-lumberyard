# Starting and Stopping the Session Service

<a id="source-starting-and-stopping-the-session-service"></a> <a id="source-starting-and-stopping-the-session-service-1"></a> <a id="source-starting-a-session-service"></a> <a id="source-stopping-a-session-service"></a> <a id="source-examples-2"></a> <a id="source-starting-and-stopping-with-gridmatestartgridmateservice"></a>

Hosting or joining sessions is the job of the session service, represented by the `GridMate::SessionService` abstract class.

At creation time, a session service takes a descriptor class derived from `GridMate::SessionServiceDesc` as one of its constructor arguments.

Here are the `GridMate::SessionService` implementations that ship with the base Lumberyard engine.

****

| Implementation | Descriptor | Description |
| --- | --- | --- |
| GridMate::LANSessionService | GridMate::SessionServiceDesc | Sessions hosted over a local area network. |

### Starting a Session Service

Each `GridMate::IGridMate` instance can hold no more than one session service.

**Note**
Trying to register more than one session service raises an assert and replaces whatever session service was registered before.

There are two ways to get a session service running:
+ Build a session service object and register it with GridMate.
+ Register a session service object that already exists with GridMate.

****

| Starting Method | Details |
| --- | --- |
| GridMate::StartGridMateService() | Creates a session service object and registers it with GridMate::IGridMate. |
| GridMate::RegisterService() | Registers an existing session service object with GridMate::IGridMate. |

### Stopping a Session Service

How you stop the session service comes down to how you started it.

****

| Starting Method | Stopping Method | Details |
| --- | --- | --- |
| GridMate::StartGridMateService() | See details. | The session service is stopped when GridMate::IGridMate is destroyed by using the GridMate::GridMateDestroy() method. |
| GridMate::RegisterService() | GridMate::UnregisterService() | The session is service is stopped and memory freed when GridMate::UnregisterService() is called. |

### Examples

GridMate is assumed to be initialized in the examples that follow.

### Starting and Stopping with GridMate::StartGridMateService

This example relies on `GridMate::StartGridMateService`.

```
void MyClass::StartSessionService()
{
    IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

    if(gridMate)
    {
        // The session service is started and will be stopped when IGridMate is destroyed.
        GridMate::SessionServiceDesc desc;
        GridMate::StartGridMateService<GridMate::LANSessionService>(gridMate, desc);
    }
}
```
