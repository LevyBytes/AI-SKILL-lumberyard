# Audio Trigger: KillTrigger, SetMovesWithEntity, EBus Response Bus Interface, OnTriggerFinished

<a id="source-killtrigger-1"></a> <a id="source-setmoveswithentity"></a> <a id="source-ebus-response-bus-interface"></a> <a id="source-ontriggerfinished"></a>

Cancels all audio triggers that are active on an entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetMovesWithEntity

Specifies whether triggers should update position as the entity moves.

**Parameters**
`shouldTrackEntity` – Boolean indicating whether triggers should track the entity's position.

**Return**
None

**Scriptable**
Yes

### EBus Response Bus Interface

Use the following response functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](../../components/ebus/working-with-the-event-bus-ebus-system.md).

### OnTriggerFinished

Informs all listeners about an audio trigger that has finished playing (the sound has ended).

**Parameters**
`triggerId` – ID of trigger that was successfully executed.

**Return**
None

**Scriptable**
Yes
