# EBuses – Request Bus Interface: TagRequestBus: GetTags

<a id="source-gettags"></a>

Fetches the entity's list of tags.

**Parameters**
None

**Return**
const `Tags&`

**Scriptable**
No

Below is a sample script that uses the **Request Bus Interface**.

```
local enemies = TagGlobalRequestBus.Event.RequestTaggedEntities(Crc32("Enemy"));
 
local burning = TagComponentRequestBus.Event.HasTag(self.entityId, Crc32("Burning"));
```


Prerequisites: [owning section or bus context](has-tag.md).
