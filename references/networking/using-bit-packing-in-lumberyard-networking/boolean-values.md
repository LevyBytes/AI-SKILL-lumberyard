# Using Bit Packing in Lumberyard Networking

<a id="source-using-bit-packing-in-lumberyard-networking"></a> <a id="source-using-bit-packing-in-lumberyard-networking-1"></a> <a id="source-boolean-values"></a> <a id="source-implementing-bit-packing-for-a-custom-class"></a> <a id="source-1-declare-an-integer-variable-sized-to-only-the-bits-you-need"></a> <a id="source-2-provide-a-custom-marshaler"></a> <a id="source-3-pass-the-marshaler-type-as-a-dataset-argument"></a>

In memory, most built-in C++ types take more than a single byte — even a Boolean costs a byte, and on some operating systems more than that. GridMate, the Lumberyard networking system, trims networking traffic by packing your data tightly into the network payload.

### Boolean Values

GridMate is smart enough to squeeze a Boolean down to one bit. So if a replica chunk carries several Boolean fields, each one takes a single bit on the wire. In the example below, GridMate serializes `MyChunk`'s payload into a mere three bits.

```
class MyChunk : public ReplicaChunk
{
...
public:
......DataSet<bool> m_field1; // This field occupies only one bit.
......DataSet<bool> m_field2; // This field occupies only one bit.
......DataSet<bool> m_field3; // This field occupies only one bit.
};
```

**Tip**
Reaching for `AZStd::bitset` is needless and frequently less efficient. Since `AZStd::bitset` emits its payload in full bytes, packing either one Boolean or eight into it eats a whole byte. Favor `DataSet<bool>` over `DataSet<AZStd::bitset>`.

### Implementing Bit Packing for a Custom Class

The steps below walk through adding bit packing to a custom class.

### 1. Declare an Integer Variable Sized to Only the Bits You Need

To pack some custom types efficiently, declare an integer variable that consumes only as many bits as you need. This short example declares a `flags` variable that keeps its flags in a bit field.

```
struct CustomClass
{
	int flags : 4; // C declaration of an integer value that uses only 4 bits.
};
```

### 2. Provide a Custom Marshaler

You'll get the best results by supplying a custom marshaler, as below:

```
class MarshalerCustomClass
{
public:
void Marshal(WriteBuffer& wb, const CustomClass& value) const
{
       AZ::u8 tmp = value.flags;
       wb.WriteRaw(&tmp, { 0, 4 }); // Writes 4 bits and 0 bytes from 'tmp'.
}

void Unmarshal(CustomClass& value, ReadBuffer& rb) const
{
       AZ::u8 tmp = 0;
       rb.ReadRaw(&tmp, { 0, 4 }); // Reads just 4 bits and no full bytes.
       value.flags = tmp;
}
};
```

### 3. Pass the Marshaler Type as a `DataSet` Argument

Once you declare a `DataSet` for a `CustomClass` variable, just drop the marshaler type into the template arguments for `DataSet`. The syntax appears below.

```
DataSet<CustomClass, MarshalerCustomClass> m_value;
```

With this setup, the example serializes `CustomClass` in just 4 bits total.
