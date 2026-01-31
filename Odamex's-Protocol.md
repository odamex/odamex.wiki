# Overview

The Odamex client / server communication protocol is built on UDP and includes two layers - a transport layer and a message layer.

Every UDP packet in the Odamex protocol has a short header and a data payload.  The transport layer is responsible for the short header, and the messaging layer is responsible for the data payloads.

# Transport layer

The transport layer provides the following features:

- Unordered non-reliable packet delivery
- Ordered reliable packet delivery
- Compression

A packet's short header includes a 32-bit signed integer sequence number and a set of flags for managing these features.

## Non-reliable delivery

Non-reliable packets have negative-valued sequence numbers and are allowed to be dropped or received out-of-order.

## Reliable delivery

Reliable packets have serially-numbered sequence numbers which indicate their transmission order and dictate the order in which receivers must handle them.

Senders and receivers each have their own reliable packet queues which together create a sliding-window-style mechanism for managing order and reliability.

### Reliable senders

The `SequenceSender` class implements the sending-side of the reliable protocol, and the Odamex server constructs one instance per client.  It implements a circular buffer of packets for the transmission queue, and every entry in the queue represents a transmitted reliable packet plus additional metadata.  Specifically, it contains a copy of the packet's reliable message data payload, its sequence number, the tic number on which the packet originated, and an indication of whether or not the sender is awaiting acknowledgement of receipt.

Once a queue entry has been obtained with the `SequenceSender`, it is transmitted to the receiver and will be periodically checked for timely acknowledgement.  If the packet is not acknowledged by the receiver within the deadline, the packet is eligible for retransmission.  Because every client is going to have at least a little latency which is likely to jitter, the server dynamically calculates each client's deadline based on its round-trip ping time, rounded up to the nearest tic, plus 1.

If a packet begins retransmission, the packet is re-sent on every tic until the receiver acknowledges it.  Duplicate acknowledgements are ignored.

If the send queue becomes exhausted (i.e. all entries occupied by unacknowledged packets), the sender goes into "recovery mode" where no "new message" packets are allowed to be transmitted - only retransmissions are allowed.

As of Feb 2026:

- The queue is default-sized to accommodate a theoretical maximum sustained throughput of 800 KBps for a client experiencing 300 msec of latency.
- A maximum of 5 retransmssions are performed per frame, limited to the oldest 5 unacknowledged packets.
- Senders transition back out of recovery once at least 5 packets are acknowledged.

### Reliable receivers

## Compression

# Message layer

## Message type identification

## Protobuf

# How to

## How to add a new message

Adding a message involves multiple steps:

- Create a new message type in `server.proto`.
  - After adding the message, you'll likely need to do manual rebuild of the `odaproto` target in your IDE or build system.
- Add a new `svc_` message to the `svc_t` enumeration in **i_net.h** corresponding to that message.
  - This gives the message a unique numeric ID in the protocol.
- Add the new message to the list in `void InitNetMessageFormats()`, located in **i_net.cpp**.
- Add a mapping of the `svc_` enumeration to the equivalent Protocol Buffers class in `void InitMap()`, located in **svc_map.cpp**.
- Create a new function in **svc_message.cpp** that takes input values and serializes them into a protobuf message.
  - Note that this function should be taking as many parameters as possible and reaching into global state as little as possible.  This approach makes the function more flexible, though obviously there are some instances where global usage is unavoidable.
- Create a new function in **cl_parse.cpp** that parses the protobuf message and does the appropriate clientside things.
  - You can't really avoid touching global state at this point, so go nuts with whatever you need to.
- Later in **cl_parse.cpp**, add the appropriate `SV_MSG` entry inside `parseError_e CL_ParseCommand()`.