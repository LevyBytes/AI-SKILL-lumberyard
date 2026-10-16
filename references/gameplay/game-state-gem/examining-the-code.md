# GameState Gem: GameState Gem, Examining the Code, IGameState

<a id="source-gamestate-gem"></a> <a id="source-gamestate-gem-1"></a> <a id="source-examining-the-code"></a> <a id="source-igamestate"></a>

At a broad level, the GameState gem lets you track and steer whichever state your game currently occupies. Since it keeps those states on a stack, hopping back to an earlier state is painless.

Illustration: The GameState gem in Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-game-state.md)).

For information about sample game states and enabling the GameState Samples gem, see [Enabling Gems](../../gems/enabling-gems.md).

**Note**
Want a worked example of game states? Look at the [GameState Samples Gem](../game-state-samples-gem.md), which itself depends on the GameState gem. The game states it ships can be reshaped to suit your title and talk to your own game code.

### Examining the Code

What the GameState gem maintains is a stack — a [pushdown automaton] — of abstract game states. These are the code members it exposes:
+ `IGameState` – Abstract interface that all concrete game state classes must be derived from.
+ `GameStateRequests` – [EBus](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) interface that other systems use to submit requests related to the game state.
+ `GameStateNotifications` – EBus interface that other systems use to listen for events related to the game state.
+ `GameStateSystemComponent` – Implements the `GameStateRequestBus` interface and sends events over the `GameStateNotificationBus`.

### IGameState

Every concrete game state class has to derive from the `IGameState` abstract interface. As the excerpt of source below shows, the interface lays out methods for following shifts in game state.

`lumberyard_version\dev\Gems\GameState\Code\Include\GameState\GameState.h`.

```
//! Called when this game state is pushed onto the stack.
virtual void OnPushed() {};

//! Called when this game state is popped from the stack
virtual void OnPopped() {};

//! Called when this game state is set as the active game state.
virtual void OnEnter() {};

//! Called when this game state is replaced as the active game state.
virtual void OnExit() {};

//! Called each frame while this game state is the active game state.
virtual void OnUpdate() {};
```
