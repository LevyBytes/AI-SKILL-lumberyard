# Datasets: Carrier ACK Feedback, Examples, Example 1, Example 2, Example 3, Throttlers

<a id="source-carrier-ack-feedback"></a> <a id="source-examples"></a> <a id="source-example-1"></a> <a id="source-example-2"></a> <a id="source-example-3"></a> <a id="source-throttlers"></a>

Carrier ACK feedback arrived as a preview feature in Lumberyard 1.12.

With the default GridMate behavior, one change to a dataset triggers four unreliable updates followed by a single reliable update. That can put a lot of reliable packets on the network. Since reliable packets need ordering, packets that come after a lost one can't be handled until the lost packet is resent successfully, and the resulting delay can produce jitter.

You can sidestep this by switching on carrier ACK feedback.

With carrier ACK feedback turned on, a changed dataset keeps pushing its update unreliably until the receiver returns an ACK confirming it got the update. That does away with the need to send updates reliably (step 5 from the previous section). On top of that, when a dataset update is acknowledged before the grace period set by `MaxIdleTime` runs out, GridMate skips sending the extra updates and saves bandwidth.

Turn on carrier ACK feedback by setting the `k_enableAck` property of `ReplicaTarget` to `true` in the `ReplicaTarget.cpp` file, like in the example below:

```
...
bool ReplicaTarget::k_enableAck = true;
...
```

### Examples

The examples here lay out three ways you can create datasets.

### Example 1

The example below makes a `DataSet` object that relies on the default marshaler to hold a `u32` value.

```
GridMate::DataSet<AZ::u32> m_data;
```

### Example 2

The example below makes a `DataSet` object that holds a float. Thanks to the marshaler named, the data written to the network is half-float in size.

```
GridMate::DataSet<float, HalfMarshaler> m_data;
```

### Example 3

The example below makes a `DataSet` object that holds an `s32` value using the default marshaler for `s32`. Each time the `DataSet` value changes, the `MyReplicaChunk` instance has its `DataSetHandler` function invoked. That holds on both primary and proxy nodes: the event fires on local data changes for the primary and on received data changes for the proxies.

```
class MyReplicaChunk : public GridMate::ReplicaChunk
{
    void DataSetHandler(const AZ::s32& value, const GridMate::TimeContext& context) { /* Data Changed Logic */ }
    GridMate::DataSet<AZ::s32>::BindInterface<MyReplicaChunk, &MyReplicaChunk::DataSetHandler> Data;
};
```

### Throttlers

An optional throttler parameter on the template lets you throttle datasets. The throttler gets to decide whether to send the data or hold back downstream updates until some condition is satisfied. A throttler has to implement the `WithinThreshold` method with the signature below.

```
bool WithinThreshold(T previousValue, T currentValue);
```

Whatever the method returns decides whether the data goes out to the proxy peers.


Prerequisites: [owning command, object or section context](overview.md).
