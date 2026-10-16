# TriggerAreaEntityNotificationBus: TriggerAreaEntityNotificationBus, OnEntityEnteredTriggerArea, OnEntityExitedTriggerArea

<a id="source-triggerareaentitynotificationbus"></a> <a id="source-onentityenteredtriggerarea"></a> <a id="source-onentityexitedtriggerarea"></a>

Through this bus the game can watch for trigger-related events tied to one particular entity. It reports each time the player moves into or out of any trigger.

#### OnEntityEnteredTriggerArea

Fired when the entity moves into `triggerID`.

**Parameters**
`triggerId` – *ID of entity that the trigger is on*

**Return**
None

**Scriptable**
Yes

#### OnEntityExitedTriggerArea

Fired when the entity moves out of `triggerID`.

**Parameters**
`triggerId` – *ID of entity that the trigger is on*

**Return**
None

**Scriptable**
Yes

Below is a sample script that uses the EBus interface.

```
local triggerexample =
{
    Properties =
    {
    }
}
 
function triggerexample:OnActivate()
    self.triggerHandler = TriggerAreaEntityNotificationBus.Connect(self, self.entityId)
end
 
function triggerexample:OnDeactivate()
    self.triggerHandler:Disconnect()
end
 
function triggerexample:OnEntityEnteredTriggerArea(entityId)
    Debug.Log("------- TRIGGERED.")
end
 
return triggerexample
```
