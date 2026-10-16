# Carrier: Carrier, Channels and Message Priorities, Customizable Classes, CarrierDesc, CarrierDesc Parameters

<a id="source-carrier"></a> <a id="source-carrier-1"></a> <a id="source-channels-and-message-priorities"></a> <a id="source-customizable-classes"></a> <a id="source-carrierdesc"></a> <a id="source-carrierdesc-parameters"></a>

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
+ [Channels and Message Priorities](carrier.md)
+ [Customizable Classes](carrier.md)
+ [CarrierDesc](carrier.md)
+ [Carrier Message Structure](carrier-message-structure.md)
+ [The TCP Stream Driver](the-tcp-stream-driver.md)
+ [Using Windows Registered I/O with GridMate](using-windows-registered-i-o-with-grid-mate.md)
