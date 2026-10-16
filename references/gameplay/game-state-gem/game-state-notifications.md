# GameState Gem: GameStateNotifications

<a id="source-gamestatenotifications"></a>

Whenever the game moves from one state to the next, the `GameStateNotificationBus` fires its `OnActiveGameStateChanged` method. The source is in the `lumberyard_version\dev\Gems\GameState\Code\Include\GameState\GameStateNotificationBus.h` file.

```
//! Called when a game state transition occurs.
//! \param[in] oldGameState - The old game state being transitioned from (can be null).
//! \param[in] newGameState - The new game state being transitioned into (can be null).
virtual void OnActiveGameStateChanged(AZStd::shared_ptr<IGameState> oldGameState,
                                      AZStd::shared_ptr<IGameState> newGameState) {}
```


Prerequisites: [owning command, object or section context](examining-the-code.md).
