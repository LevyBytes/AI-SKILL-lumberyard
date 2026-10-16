# TriggerAreaNotificationBus: TriggerAreaNotificationBus, OnTriggerAreaEntered, OnTriggerAreaExited

<a id="source-triggerareanotificationbus"></a> <a id="source-ontriggerareaentered"></a> <a id="source-ontriggerareaexited"></a>

Through this bus the game can watch for events tied to one particular trigger. It reports every entity that moves into and out of this trigger.

#### OnTriggerAreaEntered

Tells listeners when `enteringEntityId` moves into this trigger.

**Parameters**
`enteringEntityId` – *ID of entity that has entered this trigger*

**Return**
None

**Scriptable**
Yes

#### OnTriggerAreaExited

Tells listeners when `enteringEntityId` moves out of this trigger.

**Parameters**
`enteringEntityId` – *ID of entity that has exited this trigger*

**Return**
None

**Scriptable**
Yes
