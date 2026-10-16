# Data types in serialized JSON: Vectors, Containers, Array types, Map types, Miscellaneous types

<a id="source-vectors"></a> <a id="source-containers"></a> <a id="source-array-types"></a> <a id="source-map-types"></a> <a id="source-miscellaneous-types"></a>

You can serialize 2D, 3D, and 4D vectors. An N-dimensional vector serializes to a JSON array of N floating point numbers ordered as X, Y, Z, and W.

On the way back in, a vector can be read from an array of any length, though only as many elements as the target type holds get consumed. When the array is shorter than the vector type, the leftover vector components default to 0. Each array element follows the deserialization rules for the vector elements' C++ floating point type. Vectors can also come from JSON objects, whose keys match the vector component names in a case-insensitive comparison; any other keys are skipped, and components whose keys are absent fall back to the default.

### Containers

A spread of `AZStd` containers can be serialized: the *array*, *vector*, *list*, *set*, *map*, and *tuple* types are all covered.

### Array types

These types serialize to JSON arrays:
+ `AZStd::array`
+ `AZStd::fixed_vector`
+ `AZStd::forward_list`
+ `AZStd::list`
+ `AZStd::vector`
+ `AZStd::pair`
+ `AZStd::tuple`
+ `AZStd::set` - Values in the serialized array are sorted
+ `AZStd::unordered_set` - Values in the serialized array are sorted

Reading a JSON array back into a C++ array, list, vector, set, pair, or tuple is a straight element-for-element conversion. Each array element gets coerced into the target container's value type per the rest of the JSON deserialization rules. Where elements are missing, the container's value type default fills in; where there are extras, they're dropped. Hand any of these C++ types something that isn't a JSON array and deserialization fails with a conversion error.

### Map types

How map types (`AZStd::map`, `AZStd::unordered_map`, `AZStd::unordered_multimap`) serialize hinges on the type of their keys. A map keyed by a serializable string type (`AZStd::string` or `OSString`) serializes straight to a JSON object whose key/value pairs match. Any other key type sends the map to a JSON array in which each element is one key/value pair. For instance, the map `AZStd::map<uint8_t,uint8_t> = {0:1, 2:3}` serializes to the JSON array `[{"Key": 0, "Value": 1}, {"Key": 2, "Value": 3}]`.

### Miscellaneous types

JSON serialization covers two more internal types: *UUID* and *color*.

`AZ::Uuid` values become JSON strings via `AZ::Uuid::ToString()`, and those strings turn back into UUIDs through `AZ::Uuid::CreateString()`.

Color types serialize to JSON arrays of 3 float values for RGB and 4 for RGBA. A JSON array of 3 or 4 values deserializes straight back to RGB or RGBA, but a color can come from a JSON object too. For that, the object must carry exactly one key from the names below, paired with a value of the matching type.

**Color deserialization from JSON objects**

| Key | Value type | Example |
| --- | --- | --- |
| RGB | Array of 3 floating point elements. | { "RGB" : [1.0, 0.3, 0.2] } |
| RGBA | Array of 4 floating point elements. | { "RGBA" : [1.0, 0.3, 0.2, 0.8] } |
| RGB8 | Array of 3 integer elements with values in the range [0, 255]. | { "RGB8" : [255, 77, 51] } |
| RGBA8 | Array of 4 integer elements with values in the range [0, 255]. | { "RGBA8" : [255, 77, 51, 204] } |
| HEX | A string containing 3 8-bit hex values representing the colors. | { "HEX" : "FF4D33" } |
| HEXA | A string containing 4 8-bit hex values representing the colors and alpha channel. | { "HEXA" : "FF4D33CC" } |


Prerequisites: [owning section or bus context](primitives.md).
