# TriggerAreaRequestsBus: TriggerAreaRequestsBus, AddRequiredTag, RemoveRequiredTag, AddExcludedTag, RemoveExcludedTag

<a id="source-triggerarearequestsbus"></a> <a id="source-addrequiredtag"></a> <a id="source-removerequiredtag"></a> <a id="source-addexcludedtag"></a> <a id="source-removeexcludedtag"></a>

Handles the requests made to the Trigger Area component through this EBus interface.

### AddRequiredTag

Appends a required tag to the current component's activation filtering criteria.

**Syntax**

```
void AddRequiredTag(const Tag& requiredTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requiredTag | Tag | The tag being added to the activation filtering criteria. |

### RemoveRequiredTag

Strips a required tag out of the current component's activation filtering criteria.

**Syntax**

```
void RemoveRequiredTag(const Tag& requiredTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requiredTag | Tag | The tag being removed from the activation filtering criteria. |

### AddExcludedTag

Appends an excluded tag to the current component's activation filtering criteria.

**Syntax**

```
void AddExcludedTag(const Tag& excludedTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| excludedTag | Tag | The excluded tag being added to the activation filtering criteria. |

### RemoveExcludedTag

Strips an excluded tag out of the current component's activation filtering criteria.

**Syntax**

```
void RemoveExcludedTag(const Tag& excludedTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| excludedTag | Tag | The excluded tag being removed from the activation filtering criteria. |
