# PhysX World Programming Notes: PhysX World Programming Notes, World ID, Step Constants

<a id="source-physx-world-programming-notes"></a> <a id="source-physx-world-programming-notes-1"></a> <a id="source-world-id"></a> <a id="source-step-constants"></a>

A physics object can only be simulated while it lives within a world. Running more than one world serves purposes such as these:
+ Previewing the outcome of an action in the original world. As an example, the second world could display the state of a block tower five seconds after it gets toppled in the first world.
+ Isolating a group of objects you'd rather keep separate from the main world. For instance, the motion of items hanging off a player's belt could be simulated on their own.
+ Working around the hardware or software ceiling on one big world. Splitting that world into several smaller ones and shifting objects between them produces the appearance of one large world.

Within `ActionGame`, the PhysX gem spins up a world on its own using the default ID `AZPhysicalWorld`. Every object lands in this world by default and is simulated on each frame. The relevant source lives here: `lumberyard_version\dev\Gems\CryLegacy\Code\Source\CryAction\ActionGame.*`)

### World ID

An ID of type `AZ::Crc32` addresses each world the PhysX gem creates. That ID is what you pass to reach the `WorldRequestBus`.

When the game holds just one world, reach `WorldRequestBus` through `BroadcastResult`, like this:

```
// Single world setup
RayCastHit choose;
WorldRequestBus::BroadcastResult(choose, &WorldRequests::RayCast, request);
```

For a game with several worlds, switch to `EventResult` and supply the world ID, as shown here:

```
// Multiple world setup
RayCastHit choose;
WorldRequestBus::EventResult(choose, AZ_CRC("AZPhysicalWorld"), &WorldRequests::RayCast, request);
```

**Note**
A game that spins up several worlds is responsible for tracking which objects go into each one.

### Step Constants

Step constants on `Physics::WorldSettings` are configurable at the moment `PhysXWorld` is created. See [World Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-global.md#physx-configuration-global-world) for more.
