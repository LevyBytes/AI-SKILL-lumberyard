# SimpleStateComponentRequestBus: GetCurrentState

<a id="source-getcurrentstate"></a>

Returns the state that is currently active.

**Syntax**

```
const char* GetCurrentState()
```

**Returns:** The active state.

**Return Type:** `const char*`

**Default Return:** `nullptr`


Prerequisites: [owning SimpleStateComponentRequestBus context](set-state.md).
