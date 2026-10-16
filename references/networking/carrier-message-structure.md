# Carrier Message Structure: Carrier Message Structure, Datagram Format, Message Format, System Messages, ACK, ClockSync

<a id="source-carrier-message-structure"></a> <a id="source-carrier-message-structure-1"></a> <a id="source-datagram-format"></a> <a id="source-message-format"></a> <a id="source-system-messages"></a> <a id="source-ack"></a> <a id="source-clocksync"></a>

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
