# AudioListenerComponentRequestBus: AudioListenerComponentRequestBus, SetRotationEntity

<a id="source-audiolistenercomponentrequestbus"></a> <a id="source-setrotationentity"></a>

Messages handled through this EBus interface are serviced by `AudioListenerComponent` instances.

### SetRotationEntity

Names the entity whose rotation the audio listener follows.

**Syntax**

```
void SetRotationEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |
