# Remote Procedure Calls \(RPCs\): Custom Parameters, Invoking RPCs and RPC Type Traits

<a id="source-example-4"></a> <a id="source-example-5"></a> <a id="source-rpc-type-traits"></a>

Should you want to pass a custom class as an RPC parameter, you first have to write a marshaler for it, as shown below.

```
struct MyClass
{
    AZ::Crc32 m_name;
    AZ::u32 m_value;
};

namespace GridMate
{
    template<>
    class Marshaler<MyClass>
    {
    public:
        static const AZStd::size_t MarshalSize = Marshaler<AZ::Crc32>::MarshalSize + sizeof(AZ::u32);
 
        void Marshal(WriteBuffer& wb, const MyClass& value) const
        {
            wb.Write(value.m_name);
            wb.Write(value.m_value);
        }
        void Unmarshal(MyClass & value, ReadBuffer& rb) const
        {
            rb.Read(value.m_name);
            rb.Read(value.m_value);
        }
    };
}
```

You might declare an RPC that passes a parameter of that class like so:

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc4Handler(const MyClass& value, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<const MyClass&>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc4Handler> Rpc4;
};
```

In `Rpc4`, the lone argument is a `const` reference to a `MyClass` object. Specifying `const MyClass&` signals that the `Rpc4Handler` function accepts a `const` reference, which spares you copying the object as it's handed to the handler function. Under the hood, GridMate holds a temporary `MyClass` value, and that's what the reference points at; this temporary referent is cleaned up once the RPC has run. The same trick works for marshaling objects wrapped in smart pointers.

### Example 5

To invoke an RPC on a particular chunk instance, you just call the RPC, as the example below shows.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    bool Rpc5Handler(AZ::u32 val, const GridMate::RpcContext& context) { /* RPC Logic */ }
    GridMate::Rpc<GridMate::RpcArg<AZ::u32>>::BindInterface<MyReplicaChunk, &MyReplicaChunk::Rpc1Handler> Rpc5;
};

void Foo(MyChunkType* myChunkInstance)
{
    myChunkInstance->Rpc5(1);
}
```

`Rpc5` is an RPC that takes a single parameter of type `u32` and relies on the default `u32` marshaler. Calling `Foo` fires the RPC on the replica chunk instance, handing it a value of `1`.

### RPC Type Traits

RPCs accept an optional `typetraits` parameter. The `traits` class is expected to carry the traits below.

****

| Trait | Default Value | Description |
| --- | --- | --- |
| s_isReliable | true | Uses reliable transmission to send the RPC. |
| s_isPostAttached | true | Forces any dirty datasets to also be sent reliably in advance. This is useful if the RPC relies on the data in the datasets to be up to date on the destination peer. |


Prerequisites: [owning command, object or section context](examples.md).
