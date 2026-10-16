# GameState Samples Gem: GameState Samples Gem, Game States Included, Flow of Game States, Possible Uses

<a id="source-gamestate-samples-gem"></a> <a id="source-gamestate-samples-gem-1"></a> <a id="source-game-states-included"></a> <a id="source-flow-of-game-states"></a> <a id="source-possible-uses"></a>

Riding on top of the [GameState Gem](game-state-gem/examining-the-code.md), the GameState Samples gem hands you a ready-made batch of game states that drive a game's overall progression.

Illustration: The GameState Samples gem in Project Configurator. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-game-state-samples.md)).

For information about enabling the GameState Samples gem, see [Enabling Gems](../gems/enabling-gems.md).

### Game States Included

Below are the game states bundled with the GameState Samples gem — the kind that typically show up at the start, the middle, and the close of a game.
+ **Main menu state** – Lets any level in the project load when a button is clicked.
+ **Level loading state** – Puts a stand-in loading screen on display.
+ **Level running state** – Stays active for the duration of play.
+ **Level paused state** – Offers a way to resume, or to head back to the main menu and pick a different level.
+ **Other states** – States that respond to the player signing in or out and to controllers connecting or disconnecting.

### Flow of Game States

How the gem's default game states move from one to another is laid out in the diagram that follows.

Illustration: Flow of game states in the GameState Samples gem. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-game-state-samples.md)).

### Possible Uses

Here are a few directions you might take the GameState Samples gem:
+ **Copy** – Bring the gem into your game project and treat it as a launch pad you customize from there. This route gives you the widest latitude. Don't, however, enable the GameState Samples gem in Project Configurator; instead, copy each `IGameState`-derived class from the gem into your project. (Source lives in the `lumberyard_version\dev\Gems\GameStateSamples\Code\Include\GameStateSamples\` directory.) Unlike the other two options below, this one lets you reshape the samples freely to match exactly what your game needs.
+ **Derive** – Subclass the code to author your own game states. Reach for this when you mostly want the sample states' behaviour with only small tweaks. A custom main menu class, for instance, might read:

```
  MyCustomMainMenu : public GameStateMainMenu
```

From there, inheritance lets you swap in a different main menu UI Canvas. The downside of this "derivation" route is that part of your logic ends up in the gem and part in your game code, which can make the result tricky to trace or debug.
+ **Modify** – Edit the GameState Samples gem itself. This isn't advised, since a gem can't depend on the game and so has no real way to talk to anything game-specific.
