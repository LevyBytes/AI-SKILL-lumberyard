# EntityBus: EntityBus, OnEntityActivated, OnEntityDeactivated

<a id="source-entitybus"></a> <a id="source-onentityactivated"></a> <a id="source-onentitydeactivated"></a>

Sends out the events particular to a single entity.

### OnEntityActivated

Signals that the entity has finished activating. Should the entity already be active when a handler connects to the bus, the `OnEntityActivated` event is delivered right away.

**Syntax**

```
void OnEntityActivated(const AZ::EntityId&)
```

### OnEntityDeactivated

Signals that the entity is on the verge of being deactivated.

**Syntax**

```
void OnEntityDeactivated(const AZ::EntityId&)
```
