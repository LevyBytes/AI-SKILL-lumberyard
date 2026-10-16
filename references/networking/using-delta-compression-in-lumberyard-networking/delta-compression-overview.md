# Using Delta Compression in Lumberyard Networking

<a id="source-using-delta-compression-in-lumberyard-networking"></a> <a id="source-using-delta-compression-in-lumberyard-networking-1"></a> <a id="source-delta-compression-overview"></a> <a id="source-delta-range"></a> <a id="source-calculating-payload-reduction"></a>

Lumberyard networking's delta compression feature is there to cut down the network traffic that [dataset](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/network-replicas-data-sets.md) updates produce.

Out of the box, whenever an uncompressed dataset changes, GridMate spreads that change by sending the dataset's entire contents across the network. You declare such a dataset like this:

```
GridMate::DataSet<float> m_myFloat;
```

Each update to that dataset costs four bytes on the wire. To shrink it, apply a compression marshaler such as the `HalfMarshaler` from `lumberyard_version\dev\Code\Framework\GridMate\GridMate\Serialize\CompressionMarshal.h`.

The syntax below declares a dataset that runs through the `HalfMarshaler` compression marshaler:

```
GridMate::DataSet<float, HalfMarshaler> m_myFloat;
```

That marshaler brings the network payload down to two bytes, though you give up a little precision for it.

### Delta Compression Overview

From Lumberyard version 1.18 onward, GridMate's delta compression feature can take the payload down further still — to a single byte per dataset update.

Delta compression trims the payload by transmitting only what changed (the "delta") rather than the whole dataset. Take a float moving from 0.2 to 0.3: you can express that as +0.1 and pack it into one byte. Against a plain dataset, that cuts the average float payload by 66 percent, or by 50 percent measured against a half-marshaler-compressed dataset.

Delta compressed datasets are supported in GridMate for the two types used most: `float` and `AZ::Vector3`.

Here's the syntax for declaring delta compressed datasets.

```
#include <GridMate/Replica/DeltaCompressedDataSet.h>
DeltaCompressedDataSet<float, 5> m_myDeltaCompressedFloat;
DeltaCompressedDataSet<AZ::Vector3, 1> m_myDeltaCompressedVector3;
```

As a template, `DeltaCompressedDataSet` expects two parameters or more — first a type, then an unsigned integer giving the delta range. That range parameter is explained just below.

### Delta Range

Unique to delta compression datasets, the delta range parameter sets how precise the delta compression is. It behaves as a threshold: once the dataset shifts by more than the delta range, the whole dataset gets sent.

Back in the earlier example, with a starting value of 0, changes that stay between -5 and +5 collapse into one byte.

For the math, delta compression's precision is twice the delta range divided by 255, which is one byte's worth of size. So a delta range of 5 yields a precision of `5*2/255=0.04`.

**Important**
Watch your values' precision needs closely. The finest precision a `DeltaCompressedDataSet` can reach uses a delta range of 1, as below:

```
DeltaCompressedDataSet<float, 1> m_highestPrecisionExample;
```
That gives a precision of `1*2/255=0.0078`.

**Note**
One way around this precision floor is to switch the unit you measure in. Send millimeters instead of meters, for example.

### Calculating Payload Reduction

Say a delta compressed dataset is declared like this:

```
DeltaCompressedDataSet<float, 5> m_myDeltaCompressedFloat;
```

When a change comes in under five (the configurable value in the second template parameter), the update is delta-encoded into one byte. Anything larger sends a full value.

The table below traces how a sample delta compressed dataset behaves, in chronological order.

****

| Chronological Order | Value | Bytes Sent | Description |
| --- | --- | --- | --- |
| 1 | 0.0 | 4 | Because this is the first value, it is sent as a full update. |
| 2 | 0.1 | 1 | The change is less than five, so a one-byte delta is sent. |
| 3 | 4.9 | 1 | The change is still less than five, so a one-byte delta is sent. |
| 4 | 5.1 | 4 | The change is greater than five, so a full update is sent. |
| 5 | 5.3 | 1 | The change since the last full update is less than five (`5.3-5.1=0.2`), so a one-byte delta is sent. |

Over time, a slowly changing float value works out to about 1.4 bytes per update.
