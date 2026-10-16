# AttachmentComponentRequestBus: AttachmentComponentRequestBus, Attach, Detach, SetAttachmentOffset

<a id="source-attachmentcomponentrequestbus"></a> <a id="source-attach"></a> <a id="source-detach"></a> <a id="source-setattachmentoffset"></a>

Messages handled by the `AttachmentComponent`. The `AttachmentComponent` lets one entity "stick" to a chosen bone on a target entity.

### Attach

Switch the attachment target. The entity drops away from whatever target it had before.

**Syntax**

```
void Attach(AZ::EntityId targetId, const char* targetBoneName, const AZ::Transform& offset)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | Specifies the ID of the entity to attach to. |
| targetBoneName | char | Specifies the bone on the target entity to attach to. If the target bone is not found, then attach to the target entity's transform origin. |
| offset | AZ::Transform | The attachment's offset from the target. |

### Detach

Releases an entity from its target.

**Syntax**

```
void Detach()
```

### SetAttachmentOffset

Adjusts an entity's offset relative to its target.

**Syntax**

```
void SetAttachmentOffset(const AZ::Transform& offset)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| offset | AZ::Transform | The offset from the target. |
