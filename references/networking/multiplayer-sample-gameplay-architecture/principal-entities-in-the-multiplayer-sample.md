# Multiplayer Sample Gameplay Architecture

<a id="source-multiplayer-sample-gameplay-architecture"></a> <a id="source-multiplayer-sample-gameplay-architecture-1"></a> <a id="source-principal-entities-in-the-multiplayer-sample"></a> <a id="source-common-components"></a> <a id="source-ships"></a> <a id="source-asteroids"></a> <a id="source-gravity-wells"></a> <a id="source-bullets"></a> <a id="source-collectibles"></a> <a id="source-multiplayer-sample-gameplay-systems"></a> <a id="source-game-manager"></a> <a id="source-score-attack-game-mode"></a> <a id="source-asteroid-manager"></a> <a id="source-collectible-manager"></a> <a id="source-spawn-manager"></a> <a id="source-multiplayer-sample-network-architecture"></a>

Five core entities, plus the same number of supporting gameplay systems, make up the Multiplayer sample. What follows is a conceptual walkthrough of how the Multiplayer sample is put together.

### Principal Entities in the Multiplayer Sample

Ships, asteroids, gravity wells, bullets, and collectibles are the Multiplayer sample's principal entities, and several components are shared among them.

### Common Components

These components are held in common by the game's principal entities:
+ `SimpleSpacePhysicsComponent` – Lets objects travel through space and feel the pull of gravity.
+ `CollisionSystemComponent` – Lets objects interact with one another in the world.
+ `NetBindingComponent` – Switches on the net binding code of an entity's other components and tells the game the entity ought to be replicated over the network.

### Ships

A variety of ships in the Multiplayer sample illustrate how a selectable game state can sync from a client to a session at the moment a player first joins. Varied ship types also make for varied play experiences — some carry long-range weapons, while others are short-range or unarmed. The components tied to ships are these:
+ `ShipComponent` – Tells Lumberyard that an object is a ship. On the host it also receives whatever commands the player issues and converts them into the motion that drives the ship.
+ `ShipGunComponent` – Looks after firing bullets.
+ `ActiveModifiersComponent` – Oversees the modifiers acting on the ship.
+ `CollectibleInterpreterComponent` – Slots an interpretation layer in so that what a collectible actually grants as a modifier can vary, letting a collectible be implemented to suit the ship type. As an example, a gun-bearing ship that picks up a collectible receives a special laser, whereas a weaponless ship gets a non-weapons [buff].
+ `HealthComponent` – Tracks the ship's relative health for as long as it stays operational.

### Asteroids

Of every slice in the Multiplayer sample, asteroids are the most plentiful. They come in three sizes (small, medium, and large) and behave identically while intact. On destruction, though, they differ, spawning varying counts of asteroids and collectibles. Carpeting the playfield with them opens the door to optimization techniques that deliver a decent visual result without burning through bandwidth. The components tied to asteroids are these:
+ `AsteroidComponent` – Marks an object as an asteroid to the game engine.
+ `DeathActionComponent` – Lets actions fire when the object is destroyed. In the sample, the `DeathActionComponent` spawns extra asteroids and collectibles.
+ `DamageComponent` – Sets how much damage the asteroid inflicts when it strikes a ship.
+ `HealthComponent` – Sets how much damage an asteroid can absorb before being destroyed.

### Gravity Wells

By destroying and spawning objects even when no one is interacting, gravity wells keep the action going and stop the game state from stalling out. The components tied to gravity wells are these:
+ `GravityWellComponent` – Marks an object as a gravity well.
+ `GravitySourceComponent` – Exerts gravity on physical objects and pulls them toward the source object.

### Bullets

Ships rely on bullets to wear down asteroids and one another. Using bullets propels gameplay and racks up points. The components tied to bullets are these.
+ `BulletComponent` – Marks an object as a bullet.
+ `DamageComponent` – Sets how much damage a bullet inflicts when it strikes a ship or asteroid.

### Collectibles

Collectibles bring fun and a sense of stakes to the game while giving a means to enable and test dynamic, in-game tweaks to systems that are otherwise static. The sample leans on collectibles to test how constantly shifting objects are handled, aiming to strike the right balance between a natural look and good controllability. The component tied to collectibles is this.
+ `CollectibleComponent` – Marks an object as a collectible.

### Multiplayer Sample Gameplay Systems

The game logic that's central to running the game is handled by the Multiplayer sample's gameplay systems.

### Game Manager

General game logic — starting and ending the game, running the results screens, and other duties not owned by individual game modes — all falls to the `GameManagerComponent`. It runs strictly as a server-only component. Ordinarily a component like this would be confined to a dedicated server and kept out of any player build of the game. It syncs no data and isn't replicated across the network.

### Score Attack Game Mode

Together with the `GameManagerComponent`, the `ScoreAttackGameModeComponent` supplies the rules of play and syncs score-attack data out to players.

### Asteroid Manager

New asteroids are created and their lifespans overseen by the `AsteroidManagerComponent`, which decides where, how, and how many asteroids enter the game. Though it ships with the level, this component syncs no data and shouldn't be bundled into a player build of the game.

### Collectible Manager

Whenever asteroids are destroyed, the `CollectibleManagerComponent` responds by spawning collectibles. Though it ships with the level, this component syncs no data and shouldn't be bundled into a player build of the game.

### Spawn Manager

Wrapping the **[Spawner](../../components/spawner/component-properties.md)**, the `SpawnManagerComponent` lets the sample spawn objects in elaborate ways without needing several spawner components. The spawn manager makes it easy to automate variation among spawned entities. For instance, when an asteroid spawns, you can name a general type and let the spawn manager pick the specific type at random from those it supports — sparing you from stating a type on every spawn request.

The approach also keeps maintenance simple, since it lets one object handle every object of a given type. All asteroids, for example, are defined in a single place and tagged distinctly (`SmallAsteroid`, `MediumAsteroid`, or `LargeAsteroid`). That holds down both the number of interactions the objects need and the volume of information they have to trade.

Within the sample, just one object manager (an asteroid or collectible manager, for instance) knows where an object's spawner is located, and that location typically sits on the object itself.

### Multiplayer Sample Network Architecture

A server-authoritative architecture underpins the sample. Client-side input is handled on the player and turned into RPCs, which the server then processes.
