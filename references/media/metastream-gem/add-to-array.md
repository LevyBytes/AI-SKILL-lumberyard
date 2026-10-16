# Metastream Gem: Add to Array, Add to Object

<a id="source-add-to-array"></a> <a id="source-add-to-object"></a>

To add an object to an array, use the following syntax:

```
void MetastreamRequests::AddStringToArray(const char* table, const char* arrayName, const char* value)
void MetastreamRequests::AddBoolToArray(const char* table, const char* arrayName, bool value)
void MetastreamRequests::AddVec3ToArray(const char* table, const char* arrayName, const Vec3 & value)
void MetastreamRequests::AddDoubleToArray(const char* table, const char* arrayName, double value)
void MetastreamRequests::AddUnsigned64ToArray(const char* table, const char* arrayName, AZ::u64 value)
void MetastreamRequests::AddSigned64ToArray(const char* table, const char* arrayName, AZ::s64 value)
void MetastreamRequests::AddObjectToArray(const char* table, const char* destArrayName, const char* sourceObjectName)
```

Definitions for the parameters listed:

`table`
The table's name.

`arrayName`
Which array to add. With no array present, an empty one is added. After it lands in the cache, the array is removed.

`value`
What to push into the array. A bool shows up in the JSON doc as `true` or `false`; signed, unsigned, and double values become JSON numbers; strings are UTF8 and are escaped where needed.

`arrayName`
Which array to add to. If none exists, one is built.

`destArrayName`
Which destination array to add to. If none exists, one is built.

`sourceObjectName`
Which object to push into the array. With no object present, a NULL object is added. After it lands in the cache, the object is removed.

Not one of the above returns a value.

#### Add to Object

To add an object to an object, use the following syntax:

```
void MetastreamRequests::AddArrayToObject(const char* table, const char* destObjectName, const char* key, const char* srcArrayName)
void MetastreamRequests::AddObjectToObject(const char* table, const char* destObjectName, const char* key, const char* sourceObjectName)
void MetastreamRequests::AddStringToObject(const char* table, const char* objectName, const char* key, const char* value)
void MetastreamRequests::AddBoolToObject(const char* table, const char* objectName, const char* key, bool value)
void MetastreamRequests::AddVec3ToObject(const char* table, const char* objectName, const char* key, const Vec3 & value)
void MetastreamRequests::AddDoubleToObject(const char* table, const char* objectName, const char* key, double value)
void MetastreamRequests::AddUnsigned64ToObject(const char* table, const char* objectName, const char* key, AZ::u64 value)
void MetastreamRequests::AddSigned64ToObject(const char* table, const char* objectName, const char* key, AZ::s64 value)
```

Definitions for the parameters listed:

`table`
The table's name.

`key`
The key's name.

`objectName`
Which object to add. If none exists, one is built.

`value`
What to add. An existing value gets updated. A bool shows up in the JSON doc as `true` or `false`; signed, unsigned, and double values become JSON numbers; strings are UTF8 and are escaped where needed.

`srcArrayName`
Which array to add to. If none exists, one is built. Once it's added to the object, the array is removed.

`sourceObjectName`
Which object to add. With no object present, a NULL object is added. After it lands in the cache, the object is removed.

Not one of the above returns a value.
