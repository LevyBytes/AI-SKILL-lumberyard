# RandomManagerBus: RandomManagerBus, RandomFloat, RandomBool, RandomInt

<a id="source-randommanagerbus"></a> <a id="source-randomfloat"></a> <a id="source-randombool"></a> <a id="source-randomint"></a>

Supplies routines for generating random numbers.

### RandomFloat

Produces a random float.

**Syntax**

```
float RandomFloat()
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random value drawn from [0.0f, 1.0f).

**Return Type:** `float`

**Default Return:** `0.0f`

### RandomBool

Produces a random Boolean.

**Syntax**

```
bool RandomBool(const AZStd::string& tag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random Boolean.

**Return Type:** `bool`

**Default Return:** `false`

### RandomInt

Produces a random unsigned integer.

**Syntax**

```
unsigned int RandomInt(const AZStd::string& tag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | AZStd::string | The tag. |

**Returns:** A random unsigned integer.

**Return Type:** `unsigned int`

**Default Return:** `0`
