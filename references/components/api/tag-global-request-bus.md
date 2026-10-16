# TagGlobalRequestBus: TagGlobalRequestBus, RequestTaggedEntities

<a id="source-tagglobalrequestbus"></a> <a id="source-requesttaggedentities"></a>

Offers services for looking up Tags across entities.

### RequestTaggedEntities

Looks up tagged entities. A handler answers when it holds the tag (that is, it is listening on that tag's channel). Apply `AZ::EbusAggregateResults` to capture more than just the first responder.

**Syntax**

```
const AZ::EntityId RequestTaggedEntities()
```

**Returns:** The ID of one entity that holds a tag.

**Return Type:** `const AZ::EntityId`

**Default Return:** `s_invalidEntityId`
