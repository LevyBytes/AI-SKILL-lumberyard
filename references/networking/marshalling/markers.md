# Marshalling: Marshalling, Markers

<a id="source-marshalling"></a> <a id="source-marshalling-1"></a> <a id="source-markers"></a>

You push data onto the network through `WriteBuffer`, and you pull incoming data back through `ReadBuffer`. Each buffer states the [endianness] it works with.

Whether the data belongs to a `DataSet` or an RPC, all of it gets marshalled through a specialization of the `Marshaler` type. A number of marshalers come predefined for the fundamental types (`int32`, `uint16`, `bool`, `float`, and so on), along with other common types such as containers and bitfields.

Marshalers and read/write buffers work hand in hand. A marshaler moves its data types into or out of the buffer. When the type is complex, such as a class or container, that marshaler hands each field off to nested marshalers. This nesting carries on until a fundamental type lands in the buffer using the network's endianness. You can write extra custom marshalers to handle your own types or to apply domain-specific compression. The default marshalers come from [template specialization].

GridMate's base `Marshaler` class is shown below.

```
namespace GridMate
{
    template<typename T>
    class Marshaler
    {
    public:
        void Marshal(WriteBuffer& wb, const T& value);
        void Unmarshal(T& value, ReadBuffer& rb);
    };
}
```

When you don't name a `Marshaler` instance on the data set or RPC declaration, the template specialization fills in.

You'll find the default marshaler for AZCore's `Vector3` math type implemented in `Code/Framework/GridMate/GridMate/Serialize/MathMarshal.h`:

```
namespace GridMate
{
    template<>
    class Marshaler<AZ::Vector3>
    {
    public:
        typedef AZ::Vector3 DataType;
        static const AZStd::size_t MarshalSize = sizeof(float) * 3;
        void Marshal(WriteBuffer& wb, const AZ::Vector3& vec) const
        {
            Marshaler<float> marshaler;
            marshaler.Marshal(wb, vec.GetX());
            marshaler.Marshal(wb, vec.GetY());
            marshaler.Marshal(wb, vec.GetZ());
        }
        void Unmarshal(AZ::Vector3& vec, ReadBuffer& rb) const
        {
            float x, y, z;
            Marshaler<float> marshaler;
            marshaler.Unmarshal(x, rb);
            marshaler.Unmarshal(y, rb);
            marshaler.Unmarshal(z, rb);
            vec.Set(x, y, z);
        }
    };
}
```

### Markers

Look back at how `MarshalSize` was declared above. `WriteBuffer` offers the notion of markers. A marker is a placeholder you can drop into the buffer so its value can be supplied once more data has been written after it. That comes in handy for putting a length field ahead of the data it describes. Because markers demand that whatever gets inserted has a fixed length, `MarshalSize` is queried to learn that length, which is why any marshaler that writes into a marker must declare a valid `MarshalSize`.
