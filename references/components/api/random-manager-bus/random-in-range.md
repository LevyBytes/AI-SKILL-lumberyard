# RandomManagerBus: RandomInRange

<a id="source-randominrange"></a>

Produces a random unsigned integer that falls inside a given range.

**Syntax**

```
unsigned int RandomInRange(const AZStd::string& tag, unsigned int min, unsigned int max)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |
| min | unsigned int | The smallest value that may come back. |
| max | unsigned int | The largest value that may come back. |

**Returns:** A random unsigned integer that falls inside the given range.

**Return Type:** `unsigned int`

**Default Return:** `0`


Prerequisites: [owning RandomManagerBus context](random-float.md).
