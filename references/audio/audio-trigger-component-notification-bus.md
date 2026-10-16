# AudioTriggerComponentNotificationBus: AudioTriggerComponentNotificationBus, OnTriggerFinished

<a id="source-audiotriggercomponentnotificationbus"></a> <a id="source-ontriggerfinished"></a>

Messages sent by `AudioTriggerComponent` instances are handled through this EBus interface.

### OnTriggerFinished

Reports that a trigger instance has wrapped up.

**Syntax**

```
void OnTriggerFinished(const Audio::TAudioControlID triggerID)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerID | Audio::TAudioControlID | The ID of the trigger. |
