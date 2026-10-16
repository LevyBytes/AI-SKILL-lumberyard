# TagGlobalNotificationBus: TagGlobalNotificationBus, OnEntityTagAdded, OnEntityTagRemoved

<a id="source-tagglobalnotificationbus"></a> <a id="source-onentitytagadded"></a> <a id="source-onentitytagremoved"></a>

Receives notifications about global Tag components.

### OnEntityTagAdded

Signals that a tag was attached to an entity. On connecting to the tag global notification bus, your `OnEntityTagAdded` handler runs once per entity that already holds a tag. From then on, you are notified each time an entity picks up or drops a tag.

**Syntax**

```
void OnEntityTagAdded(const AZ::EntityId&)
```

### OnEntityTagRemoved

Signals that a Tag was detached from an entity.

**Syntax**

```
void OnEntityTagRemoved(const AZ::EntityId&)
```
