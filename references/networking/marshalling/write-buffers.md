# Marshalling

<a id="source-buffers"></a> <a id="source-write-buffers"></a> <a id="source-read-buffers"></a> <a id="source-predefined-marshalers"></a> <a id="source-fundamental-c-types"></a> <a id="source-container-types"></a> <a id="source-utility-types"></a> <a id="source-compression-types"></a> <a id="source-custom-marshalers"></a>

Three allocation schemes back write buffers:

**Dynamic** – Dynamically allocated and automatically grown

**Static** – Fixed size, allocated on the stack

**Static In Place** – Uses another buffer as its backing store

The `write` function defaults to the data type's default marshaler, but you're free to swap in a custom marshaler instead.

A type can be written to a network buffer in two ways:

1) The example that follows relies on the default marshaler for whatever type is handed to `Write()`. Here that's the float marshaler.

```
WriteBuffer wb;
wb.Write(1.0f);
```

2) This next example applies the `HalfMarshaler`, which halves the size of the float.

```
WriteBuffer wb;
wb.Write(1.0f, HalfMarshaler());
```

### Read Buffers

Read buffers come with built-in overflow detection and won't read any field once they've passed the end of the buffer. The `Read` method's return value lets you check for this. Keep in mind that when no data is read for a value, that value stays uninitialized.

### Predefined Marshalers

The marshalers GridMate predefines are as follows:

### Fundamental C++ Types

****

| **Floating point** | **Misc ** | **Unsigned ** | **Signed ** |
| --- | --- | --- | --- |
| `float` `double` | `char` `bool` `enum` (specify marshaled size by inheriting `enum` from a type) | `AZ::u8` `AZ::u16` `AZ::u32` `AZ::u64` | `AZ::s8` `AZ::s16` `AZ::s32` `AZ::s64` |

### Container Types

****

| **Sequence** | **Associative ** | **Explicit Marshalers ** |
| --- | --- | --- |
| `vector` `list` `string` | `map` `set` `unordered_map` `unordered_set` `multimap` `multiset` | `ContainerMarshaler` `MapContainerMarshaler` (Use these marshalers when the subtypes of the container require a non-default marshaler) |

### Utility Types

****

| **Name ** | **Description ** |
| --- | --- |
| ConversionMarshaler<SerializedType, OriginalType> | Casts statically between SerializedType (the on-the-wire type) and OriginalType (the type your code declares). |
| AZ::Crc32 | A CRC32 value. |
| AZStd::bitset | A class for arbitrary flags. |
| AZStd::pair | A std pair class. Used implicitly by the map, unordered_map, and multimap marshalers. |
| AZ::Aabb | An axis aligned bounding box. |
| AZStd::chrono::duration | A time duration in 32 bit milliseconds. |
| GridMate::UnionDataSet | A type safe tagged union designed for network transmission. |

### Compression Types

****

| **Name ** | **Description ** |
| --- | --- |
| Float16Marshaler | Compresses a float32 to float16. |
| HalfMarshaler | Compresses a float to half precision. |
| IntegerQuantizationMarshaler<Min, Max, Bytes> | Quantizes an integer in the range [Min, Max] to the number of bytes specified in Bytes. |

### Custom Marshalers

Rolling your own data marshaler just means specializing the `GridMate::Marshaler` type and supplying the expected `Marshal` and `Unmarshal` methods. When the data you write is a constant size, including the `MarshalSize` member lets the marshaler serve in places that require fixed sizes (markers, for instance).


Prerequisites: [owning command, object or section context](markers.md).
