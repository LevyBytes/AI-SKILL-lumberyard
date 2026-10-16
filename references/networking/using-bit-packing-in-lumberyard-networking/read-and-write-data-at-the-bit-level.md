# Using Bit Packing in Lumberyard Networking: 4. Read and Write Data at the Bit Level

<a id="source-4-read-and-write-data-at-the-bit-level"></a>

The next example shows `ReadBuffer` giving you direct, bit-level control over reading data.

```
bool ReadBuffer::ReadRaw(void* source, PackedSize size);
// PackedSize is a special type that you can use to define granularity at the bit level.
// For example PackedSize(0, 1) means 1 bit.
// PackedSize(4, 5) means 4 bytes and 5 bits.
// PackedSize(10) means 10 bytes.
```

`WriteBuffer` offers the same capability. The example below exercises both the `ReadBuffer` and `WriteBuffer` methods.

```
/*
* This example takes advantage of the bit packing feature in GridMate.
*/
struct CustomClass3
{
       int flags : 7; // Uses only seven bits.
       bool b; // Uses only one bit.
};
/*
* Marshaler for PackedSize objects.
*
* Note that PackedSize::additionalBits requires only 3 bits because it has a range of [0..7].
*/
class MarshalerCustomClass3
{
public:
       void Marshal(WriteBuffer& wb, const CustomClass3& value) const
       {
              AZ::u8 tmp = value.flags;
              wb.WriteRaw(&tmp, { 0, 7 });
              wb.WriteRawBit(value.b);
       }

       void Unmarshal(CustomClass3& value, ReadBuffer& rb) const
       {
              AZ::u8 tmp;
              rb.ReadRaw(&tmp, { 0, 7 });
              value.flags = tmp;
              rb.ReadRawBit(value.b);
       }
};
//////
DataSet<CustomClass3, MarshalerCustomClass3> m_field;
```


Prerequisites: [owning command, object or section context](boolean-values.md).
