# TagComponentRequestBus: TagComponentRequestBus, HasTag, AddTag, AddTags, RemoveTag

<a id="source-tagcomponentrequestbus"></a> <a id="source-hastag"></a> <a id="source-addtag"></a> <a id="source-addtags"></a> <a id="source-removetag"></a>

Offers services for handling entity tags.

### HasTag

Tests whether an entity carries a given tag.

**Syntax**

```
bool HasTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | Tag | Which tag to look for. |

**Returns:** `true` when the entity carries the given tag; otherwise `false`.

**Return Type:** `bool`

**Default Return:** `false`

### AddTag

Attaches the given tag to the entity unless it already carries it.

**Syntax**

```
void AddTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| Tag | Tag | Which tag to attach. |

### AddTags

Attaches a given set of tags to the entity when that set is not already present on it.

**Syntax**

```
void AddTags(const Tags& tags)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tags | Tags | The set of tags to attach. |

### RemoveTag

Detaches a given tag from the entity whenever that tag is present.

**Syntax**

```
void RemoveTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | Tag | Which tag to detach. |
