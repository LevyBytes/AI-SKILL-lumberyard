# Controlling Bandwidth Usage, Using Bit Packing In Lumberyard Networking, Carrier, Carrier Message Structure ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Controlling Bandwidth Usage; Using Bit Packing in Lumberyard Networking; Carrier; Carrier Message Structure; Using Windows Registered I/O with GridMate.

## Controlling Bandwidth Usage

### Controlling Bandwidth Usage

[GridMate](network-intro.md) gives you several levers for managing how much bandwidth your game consumes, among them bandwidth throttling and prioritizing [replica](network-replicas-replica.md) updates.

### Controlling the Send Rate

A widely used way to cut bandwidth in multiplayer games is to govern the server send rate through GridMate. Picture a multiplayer game hosted on a dedicated server, with clients pushing their replica changes at the default rate — 60 frames per second, say. Dialing the server send rate down (to 20 transmissions per second, for example) trims bandwidth. For this to stay smooth, the client has to interpolate the game state it gets back from the server.

Govern the server send rate in GridMate by setting how often replica data goes out:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendTimeInterval(100); // Set the send interval to 100 milliseconds. 10 updates per second will be sent.
```

A `SetSendTimeInterval` of `0` ships data at the engine's frame rate. `0` is the default.

### Bandwidth Limiter

A second approach trades some replication latency for a cap on outgoing bandwidth. GridMate lets you do this by placing a bandwidth limit on the replica manager. Hand `SetSendLimit` a byte limit, as below:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendLimit(10000); // Set the transmission limit to 10 kilobytes per second.
```

A `SetSendLimit` of `0` turns the bandwidth limiter off. `0` is the default.

### Controlling Burst Length

The GridMate limiter can also make room for brief bandwidth bursts whenever your usage isn't already maxed out, which comes in handy across plenty of games. Take a multiplayer lobby: bandwidth use there is quite light. The moment the user joins the game, though, usage jumps as the initial game state replicates from server to client. Cap how long that burst may last by passing the number of seconds you want to `SetSendLimitBurstRange`, as below:

```
ReplicaMgr* replicaManager = session->GetReplicaMgr(); // Get the replica manager instance. This assumes the session has been established.
replicaManager->SetSendLimitBurstRange(5.f); // Set the maximum permitted length of the burst to 5 seconds.
```

Bandwidth bursts are permitted for as many seconds as you specify, after which bandwidth gets capped at whatever `SetSendLimit` holds. `SetSendLimitBurstRange` defaults to 10 seconds. Should usage already sit at its limit when the burst hits, it stays capped and the `SetSendLimitBurstRange` value does nothing.

### Prioritization of Replica Updates

You can assign a priority to every [replica chunk](network-replicas-chunks.md). That priority is an integer running from `0` through `65534`, with larger numbers meaning higher priority. Higher-priority replicas go out first. The default is `32768`.

Prioritization carries the most weight alongside the bandwidth limiter, since it lets you mark which objects matter more and which matter less. Given a bandwidth cap and replicas you've prioritized well, the higher-priority objects get sent more frequently. Lower-priority objects only go out when there's bandwidth to spare.

As a convenience, GridMate ships five predefined priorities you can apply to custom replica chunks:

```
static const ReplicaPriority k_replicaPriorityHighest = 0xFFFE; // Decimal 65534, highest priority.

static const ReplicaPriority k_replicaPriorityHigh = 0xC000;    // Decimal 49152, high priority.

static const ReplicaPriority k_replicaPriorityNormal = 0x8000;  // Decimal 32768, normal priority. This is the Default.

static const ReplicaPriority k_replicaPriorityLow = 0x4000;     // Decimal 16384, low priority.

static const ReplicaPriority k_replicaPriorityLowest = 0x0000;  // Decimal 0, lowest possible priority.
```

Every chunk starts at normal priority (**`k_replicaPriorityNormal`**) by default. Use these predefined priorities directly, or build your own from them, as below:

```
// A replica chunk with this priority will be sent before all the chunks with Normal priority, but after all the chunks with High priority:
const ReplicaPriority k_myCustomPriority = (k_replicaPriorityNormal + k_replicaPriorityHigh) / 2; // (=Decimal 40960)
```

A whole replica's priority equals the highest priority among its chunks. You can set a chunk's priority once it's created or at any later point in its life, as below:

```
MyChunk::Ptr myChunk = GridMate::CreateReplicaChunk<MyChunk>(...);
myChunk->SetPriority(k_replicaPriorityLow); // Sets low priority for myChunk.
```

When chunks share a priority, they go out and arrive in creation order — replicas made earlier are sent and received first.

### Tuning Bandwidth at Runtime

While the game is live, you can tune bandwidth use through the following configuration variables (CVars):

****

| CVar | Description |
| --- | --- |
| gm_replicasSendTime | The time, in milliseconds, between replica transmissions. A value of 0 binds the interval to the GridMate tick rate. |
| gm_replicasSendLimit | The limit, in bytes, of the amount of replica data that can be sent per second. A value of 0 disables the limit. |
| gm_burstTimeLimit | The time, in seconds, that bursts in bandwidth are allowed. Bursts are allowed only if the bandwidth is not capped when the burst occurs. |

## Using Bit Packing in Lumberyard Networking

### Using Bit Packing in Lumberyard Networking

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
       AZ::u8 tmp;
       rb.ReadRaw(&tmp, { 0, 4 }); // Reads just 4 bits and no full bytes.
       value.flags = tmp;
};
```

### 3. Pass the Marshaler Type as a `DataSet` Argument

Once you declare a `DataSet` for a `CustomClass` variable, just drop the marshaler type into the template arguments for `DataSet`. The syntax appears below.

```
DataSet<CustomClass, MarshalerCustomClass> m_value;
```

With this setup, the example serializes `CustomClass` in just 4 bits total.

### 4. Read and Write Data at the Bit Level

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

## Carrier

### Carrier

Carrier is the messaging API that GridMate exposes. Its reliable UDP implementation handles both reliable and unreliable messages. Delivery is never out of order: out-of-order messages get queued when sent reliably, or thrown away when sent unreliably.

Messages travel through channels in the carrier. Channels exist to keep unrelated traffic — game state versus voice chat, say — apart. Ordering is not enforced from one channel to another.

The carrier API also exposes hooks for congestion control and traffic simulation.

### Channels and Message Priorities

A message can ride a particular channel and carry a particular priority. Ordering is always preserved among messages of the same priority on the same channel.

Channels give you a way to keep unrelated messages separate so their ordering doesn't interfere with one another. When messages land out of order, they're either dropped or queued (and so delayed), depending on their reliability. Spreading traffic across channels keeps unrelated messages from being needlessly dropped or held up. For instance, putting object replication and voice chat on separate channels means a lost reliable replication message won't drag voice chat data down with it, and the reverse holds too.

### Customizable Classes

The classes below are ones you can customize to build your own networking features:
+  **Driver** - Since Carrier hands the actual network operations off to the driver, you can supply different implementations for different operating systems and devices. That layer of abstraction lets you tap OS- or device-specific protocols from service providers like Steam. The default implementation runs on UDP and handles both IPv4 and IPv6.
+  **Simulator** - With a network simulator in place, the carrier routes all inbound and outbound traffic through it so you can model varied network conditions. Each carrier instance accepts one simulator instance. The default implementation can model distinct patterns of inbound and/or outbound latency, bandwidth caps, packet loss, and packet reordering.
+  **Traffic Control** - The traffic control module does two main jobs: it reports network statistics and it handles congestion control. Every sent or received message passes through it so it can refresh those statistics and feed back guidance on how much data to send. It also judges whether messages should count as lost and be resent by the carrier.

### CarrierDesc

`CarrierDesc` is the carrier descriptor. You hand the `CarrierDesc` structure the parameters for the current session when you create a carrier.

### CarrierDesc Parameters

The parameters below can be passed in during carrier initialization:

****

| Parameter | Data Type | Description |
| --- | --- | --- |
| m_address | const char * | Specifies the local communication address to which the driver will bind. A value of 0 specifies any address. The default is nullptr. |
| m_connectionEvaluationThreshold | float | When a disconnection is detected, specifies the threshold at which all other connections are checked using m_connectionTimeoutMS * m_connectionEvaluationThreshold to see if they are also failing because of a network failure. The default is 0.5f. |
| m_connectionTimeoutMS | unsigned int | Determines the time to allow for a connection attempt. The default is 5000 milliseconds. |
| m_disconnectDetectionPacketLossThreshold | float | Packet loss percentage threshold. Possible values are from 0.0 to 1.0, where 1.0 is 100 percent. The connection will be dropped after packet loss exceeds the value specified. The default is 0.3f. |
| m_disconnectDetectionRttThreshold | float | Specifies the RTT ([round-trip time]) threshold in milliseconds. The connection is dropped when the measured RTT is greater than the value specified. The default is 500.0f. |
| m_driver | class Driver * | Specifies a custom driver implementation. The default is nullptr. |
| m_driverIsCrossPlatform | bool | Specifies whether the driver maintains cross-OS and device compatibility. When true, the default driver drops to the most restrictive MTU ([maximum transmission unit]) across all supported operating systems and devices. The default is false. |
| m_driverIsFullPackets | bool | Specifies whether the driver ignores MTU limits. This parameter applies only to socket drivers and local area networks. An internet packet is usually around 1500 bytes. A value of true enables a maximum packet size of 64 KB. These big packets fail on the Internet but typically do not on local networks. The default is false. |
| m_driverReceiveBufferSize | unsigned int | Specifies the size of the internal receive buffer that the driver uses. A value of 0 specifies the default buffer size. This parameter can be used only if m_driver == null. The default is 0. |
| m_driverSendBufferSize | unsigned int | Specifies the size of the internal send buffer that the driver uses. A value of 0 specifies the default buffer size. This parameter can be used only if m_driver == null. The default is 0. |
| m_enableDisconnectionDetection | bool | Specifies whether the carrier drops connections when traffic conditions are bad. The default is `true`.   This parameter should be set to `false` only when debugging. |
| m_familyType | int | Specifies the protocol family that the driver uses. A value of 0 specifies the default family. |
| m_port | unsigned int | Specifies the local communication port to which the driver binds. A value of 0 specifies the port assigned by the system. |
| m_securityData | const char * | Specifies a pointer to a string with security data. The default is nullptr. |
| m_sendBatchPacketCount | int | Specifies the number of full maximum transmission size (MTU) packets to queue before a send event is triggered. You can use this parameter to batch small messages into a single packet.  The default value is `0`, which means no batching. When `m_sendBatchPacketCount` is set to `0`, all messages immediately trigger a send event on the carrier thread.  To prevent data transmission from stalling, the carrier thread times out at the time specified by the `m_threadUpdateTimeMS` parameter. When the carrier thread receives a packet, it also checks the send queue for outgoing messages.  This parameter is available in Lumberyard 1.16 and later versions. |
| m_simulator | class Simulator * | Optionally specifies a simulator through which all network messages are filtered. When specified, the carrier passes all inbound and outbound traffic through the specified simulator so that different network conditions can be simulated. You can specify one simulator instance per carrier instance. |
| m_threadCpuID | int | Restricts the carrier thread to a specific CPU core. The values that can be specified are operating system and device dependent. A value of -1 specifies no restriction. The default is -1. |
| m_threadInstantResponse | bool | Specifies whether I/O events wake up the carrier thread immediately. The default is `false`.   Setting this value to `true` typically uses more bandwidth because messages (especially small messages) are grouped less efficiently.    In Lumberyard 1.16 and later versions, `m_threadInstantResponse` affects only the reception of carrier thread packets. To send all messages immediately, the `m_sendBatchPacketCount` parameter must be set to `0` (the default). |
| m_threadPriority | int | Specifies the thread priority for the carrier thread. The values that can be specified are operating system and device dependent. A value of -100000 inherits the priority from calling thread. The default is -100000. |
| m_threadUpdateTimeMS | int | Specifies, in milliseconds, how often the carrier thread is updated. This parameter is ignored if m_threadInstantResponse is true. Possible values are from 0 through 100. In general, the time interval should be higher than 10 milliseconds. Otherwise, it is more efficient to set m_threadInstantResponse to true. The default is 30 milliseconds. |
| m_trafficControl | class TrafficControl * | Specifies a custom traffic control implementation that controls traffic flow to all connections and that handles issues like network congestion. |
| m_version | VersionType | Specifies the version of Carrier API that is being used. Carriers with mismatching version numbers are not allowed to connect to each other. The default is `1`. |

**Topics**
+ [Channels and Message Priorities](#network-carrier-channels-and-message-priorities)
+ [Customizable Classes](#network-carrier-customizable-classes)
+ [CarrierDesc](#network-carrier-carrierdesc)
+ [Carrier Message Structure](network-carrier-message-structure.md)
+ [The TCP Stream Driver](network-tcp.md)
+ [Using Windows Registered I/O with GridMate](network-carrier-rio.md)

## Carrier Message Structure

### Carrier Message Structure

This topic walks through the message structure that the `CarrierImpl` networking class — found in the `Carrier.cpp` file within the GridMate source — uses.

Throughout the sections below, a value in parentheses gives the field's length in bits. Where a field has variable length, that value is the minimum.

### Datagram Format

A datagram as a whole is laid out like this.

```
DgramID (16) | Msg1 (64+) | Msg2 (24+) | ...
```

### Message Format

The diagram below lays out the message fields that are possible. Only the first two appear in every message header; the rest are sent solely when needed. As a rule, `ChannelId` and `NumChunks` go out rarely, while `SeqNum` and `RelSeqNum` are typically sent once per datagram.

```
Flags (8) | Length (16) | ChannelId (8) | NumChunks (16) | SeqNum (16) | RelSeqNum (16) | Payload (0+)
```

### System Messages

`ACK` and `ClockSync` are among the carrier's system messages.

### ACK

The ACK system message both acknowledges received messages and keeps the connection alive. With no activity going on, an ACK carrying just the first two fields goes out; otherwise the fields actually sent depend on the pattern being acked. `LastToAck` is sent at minimum. When the acked sequence has gaps, a variable-length bit set comes into play; when it doesn't, the first sequence number being acked is included instead. The diagram below shows these possible message formats.

```
MsgId (8) | Flags (8)
MsgId (8) | Flags (8) | LastToAck (16) | AckHistoryBits (1+)
MsgId (8) | Flags (8) | LastToAck (16) | (FirstToAck (16)
```

### ClockSync

A `ClockSync` message goes out roughly once a second to keep every clock in the session aligned. Its format is below.

```
MsgId (8) | Time (32)
```

## Using Windows Registered I/O with GridMate

### Using Windows Registered I/O with GridMate

From Lumberyard version 1.16 on, the GridMate carrier works with Microsoft's [registered I/O (RIO) socket interface]. RIO is a network-traffic processing interface that delivers lower latency and higher throughput to the Windows operating system kernel. Lumberyard's RIO support lives in the `GridMate::RIOPlatformSocketDriver` class, which is fully wrapped inside the carrier `SocketDriver` class.

For the Lumberyard source, look at the `SocketDriver.*` and `SecureSocketDriver.*` files under the `lumberyard_version\dev\Code\Framework\GridMate\GridMate\Carrier\` directory.

### Prerequisites

The `SocketDriver` class slips over to the `RIOPlatformSocketDriver` class transparently once these three conditions hold:

1. The build computer supports RIO.

1. The computer that runs it supports RIO at runtime.

1. RIO has been turned on by passing `true` to the `isHighPerformance` parameter on the `SocketDriver` class or `SecureSocketDriver` class.

### Using the RIO Platform Socket Driver

To put the `RIOPlatformSocketDriver` class to work, set up a custom `SocketDriver` or `SecureSocketDriver` class and assign it to the `CarrierDesc::m_driver` field, as shown below.

**Example**

```
class MyClass : public GridMate::SessionEventBus::Handler
{
public:
  void OnSessionDelete(GridMate::GridSession* session) override;

private:
  GridMate::SocketDriver* m_driver;
};

void MyClass::JoinSession() {
  // ...

// Create an instance of SocketDriver that disables "full" (oversized) packets, enables cross-platform support, and
  // enables high performance socket interfaces.
  m_driver = new GridMate::SocketDriver(false, true, true);

// Before hosting or joining a GridMate session, set the CarrierDesc::m_driver
  // property to the instance of SocketDriver.
  GridMate::SocketDesc carrierDesc
  carrierDesc.m_driver = m_driver;

// ...
}

// At the end of the GridMate session, delete the SocketDriver instance.
void MyClass::OnSessionDelete(GridMate::GridSession* session) {
  // ...

delete m_driver;
  m_driver = nullptr;

// ...
}
```

### Caveats

Keep the following in mind when you use the RIO platform socket driver:
+ **RIO bypasses conventional socket buffers** – Since your program can't lean on operating-system buffering here, turn on `m_threadInstantResponse` in your game whenever it runs RIO.
+ **RIO buffer sizes must be large enough to handle all buffering** – Code under RIO has to preallocate fixed-size buffers, and the `RIOPlatformSocketDriver` takes care of that preallocation. It turns the [carrier descriptor](network-carrier.md#network-carrier-carrierdesc) send and receive buffer sizes into a count of full-packet buffers.
+ **The RIO platform driver is not compatible with the GridMate `m_driverIsFullPackets` setting** – A GridMate "full" packet is an oversized packet good only for certain LAN networking uses. Those packets neither route nor work with the RIO platform driver, so set `m_driverIsFullPackets` to `false` whenever you use that driver.
