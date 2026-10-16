# EBuses – Request Bus Interface: TagRequestBus: EBuses – Request Bus Interface: TagRequestBus, HasTag, AddTag, AddTags, RemoveTag, RemoveTags

<a id="source-ebuses--request-bus-interface-tagrequestbus"></a> <a id="source-hastag"></a> <a id="source-addtag"></a> <a id="source-addtags"></a> <a id="source-removetag"></a> <a id="source-removetags"></a>

The request functions below pair with the **TagRequestBus** EBus interface so your game's other components can communicate.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### HasTag

Comes back true when the entity carries the tag.

**Parameters**
const `Tag&`

**Return**
bool

**Scriptable**
Yes

### AddTag

Puts the tag on the entity unless it already had it.

**Parameters**
const `Tag&`

**Return**
None

**Scriptable**
Yes

### AddTags

Puts a list of tags on the entity, skipping any it already had.

**Parameters**
const `Tags&`

**Return**
None

**Scriptable**
No

### RemoveTag

Takes a tag off the entity if it was present.

**Parameters**
const `Tag&`

**Return**
None

**Scriptable**
Yes

### RemoveTags

Takes a list of tags off the entity wherever they were present.

**Parameters**
const `Tags&`

**Return**
None

**Scriptable**
No
