# Configuring the Multiplayer Sample for Amazon GameLift: Configuring the Multiplayer Sample for Amazon GameLift, Server-Side Configuration

<a id="source-configuring-the-multiplayer-sample-for-amazon-gamelift"></a> <a id="source-configuring-the-multiplayer-sample-for-amazon-gamelift-1"></a> <a id="source-server-side-configuration"></a>

Getting the multiplayer sample ready for Amazon GameLift means working through the required setup on both the server and the client side.

### Server-Side Configuration

On the server end, override the `GridMate::OnSessionStarted()` handler. Inside it, sync the session state and load the matching map whenever the `sv_map` CVAR has been set, using the `Multiplayer::Utils::SynchronizeSessionState()` function.

Server-side configuration code appears in the following example.

```
void GameManager::OnSessionCreated(GridMate::GridSession* session)
{
     m_gameSession = session;
     if (m_gameSession)
     {          
          if (m_gameSession->IsHost())
          {
               if (gEnv->IsDedicated())
               {
                    Multiplayer::Utils::SynchronizeSessionState(m_gameSession);
               }
          }
     }
}
```

Set these server CVARs however you need:

`gamelift_flexmatch_enable`

`gamelift_flexmatch_onplayerremoved_enable`

`gamelift_flexmatch_start_delay`

For more on these server CVARs that the Multiplayer Gem supplies, see [Server CVars](../multiplayer-gem-cvars/server-cvars.md).
