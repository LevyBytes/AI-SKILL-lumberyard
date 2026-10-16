# TagComponentRequestBus: RemoveTags, GetTags

<a id="source-removetags"></a> <a id="source-gettags"></a>

Detaches the given set of tags from the entity when that set is present on it.

**Syntax**

```
void RemoveTags(const Tags& tags)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tags | Tags | The set of tags to detach. |

### GetTags

Fetches the entity's set of tags.

**Syntax**

```
const Tags& GetTags()
```

**Returns:** The tags currently on the entity.

**Return Type:** `static Tags`

**Default Return:** `s_emptyTags`


Prerequisites: [owning TagComponentRequestBus context](has-tag.md).
