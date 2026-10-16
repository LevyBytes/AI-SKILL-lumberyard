# MannequinRequestsBus: ClearTag, SetGroupTag, ClearGroup, SetScopeContext, ClearScopeContext

<a id="source-cleartag"></a> <a id="source-setgrouptag"></a> <a id="source-cleargroup"></a> <a id="source-setscopecontext"></a> <a id="source-clearscopecontext"></a>

Removes the given tag from the action controller.

**Syntax**

```
void ClearTag(const char* tagName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tagName | char | The name of the tag to be cleared. |

### SetGroupTag

Applies a tag within the given group.

**Syntax**

```
void SetGroupTag(const char* groupName, const char* tagName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| groupName | char | The name of the group. |
| tagName | char | The name of the tag. |

### ClearGroup

Removes the tags belonging to the given group.

**Syntax**

```
void ClearGroup(const char* groupName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| groupName | char | The name of the group. |

### SetScopeContext

Assigns the scope context for the current animation controller.

**Syntax**

```
void SetScopeContext(const char* scopeContextName, const AZ::EntityId entityId, const char* animationDatabaseName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| scopeContextName | char | Name of the scope context that the animation database (.adb) file is to be attached to. |
| entityId | AZ::EntityId | Reference to an entity whose character instance will be bound to this scope context. |
| animationDatabaseName | char | The path to the animation database file. |

### ClearScopeContext

Removes the given scope context.

**Syntax**

```
void ClearScopeContext(const char* scopeContextName)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| scopeContextName | char | Name of the scope context that is to be cleared. |


Prerequisites: [owning MannequinRequestsBus context](queue-fragment.md).
