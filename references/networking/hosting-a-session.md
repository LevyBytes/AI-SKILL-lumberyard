# Hosting a Session

<a id="source-hosting-a-session-joining-a-session-searching-for-a-session-starting-and-stopping-the-session-service-"></a> <a id="source-overview"></a> <a id="source-hosting-a-session"></a> <a id="source-hosting-a-session-1"></a> <a id="source-gridmatesessionparams"></a> <a id="source-gridmatelansessionparams"></a> <a id="source-events"></a> <a id="source-examples"></a>

Once the session service is up, you host a session by calling `IGridMate::HostSession()`. You supply the session settings and configuration through the `GridMate::SessionParams` argument, which serves as a base class for particular implementations of `GridMate::SessionService.`

****

| Implementation of `GridMate::SessionService` | Implementation of `GridMate::SessionParams` |
| --- | --- |
| GridMate::LANSessionService | GridMate::LANSessionParams |

### GridMate::SessionParams

`GridMate::SessionParams` supports the parameters listed in the table below.

****

| **Parameter** | **Required** | **Default** | **Description** |
| --- | --- | --- | --- |
| m_localMember | Yes |  | This is not required for a LAN session, only for consoles. |
| m_topology | No | `ST_PEER_TO_PEER` | `ST_CLIENT_SERVER`: A client is only connected to the server. `ST_PEER_TO_PEER`: A client is connected to all other clients. |
| m_peerToPeerTimeout | No | 10000 | The time without a response, in seconds, after which a peer is disconnected. |
| m_numPublicSlots | Yes |  | The maximum number of players that can join the session. |

### GridMate::LANSessionParams

One extra parameter comes with `GridMate::LANSessionParams`.

****

| **Parameter** | **Required** | **Default** | **Description** |
| --- | --- | --- | --- |
| m_port | No | 0 | The port to monitor for search requests from other clients. If 0, this session is hidden to searches. Otherwise, the port number falls in the range from 1 through 65536. |

### Events

GridMate session service events are described in the table below.

****

| **Event** | **Description** |
| --- | --- |
| OnSessionCreated | A new session has just been created. |
| OnMemberJoined | A player has joined the session. |
| OnMemberLeaving | A player has left the session. |

### Examples

In the example that follows, a session is hosted. It presumes that GridMate is already initialized and a session service is registered.

```
bool MyClass::HostSession()
{
    GridMate::IGridMate* gridMate = gEnv->pNetwork->GetGridMate();

if(gridMate)
    {
        GridMate::LANSessionParams params;
        params.m_topology = GridMate::ST_CLIENT_SERVER;
        params.m_numPublicSlots = 10;
        params.m_port = 10000;
        params.m_flags = 0;
        params.m_localMember = gridMate->GetOnlineService()->GetUser();

GridMate::Session session = gridMate->HostSession(&params, GridMate::CarrierDesc());
        if(session != nullptr)
        {
            // The session was created successfully.
            return true;
        }
    }
    return false;
}
```
