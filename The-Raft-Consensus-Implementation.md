RAFT
====

The Aeron Raft is an implementation of the [Raft](https://ramcloud.stanford.edu/raft.pdf) consensus algorithm on top of Aeron. It follows the overall structure and rules of Raft, but has a few differences and implementation choices described here. It is designed to provide the same guarantees as the Raft algorithm described by the paper.

Streams
-------

The implementation uses a series of multicast Streams for sending messages between nodes.

**Data Stream** - A stream for sending the underlying log of messages. The leader publishes data onto this stream and followers subscribe to this data.

**Control Stream** - A stream for sending out messages related to controlling the cluster. Leaders can publish heartbeat messages onto this stream, candidates can publish request vote messages and followers can publish reply vote messages. Followers subscribe to heartbeats and candidates subscribe to reply vote messages.

**Acknowledgement Stream** - A stream for broadcasting position acknowledgement messages. Followers publish position acknowledgement messages. Leaders subscribe to position acknowledgement messages.

Message Framing
---------------

The Raft paper describes an AppendEntries message that serves both as a heartbeating mechanism for the cluster and also as a way of publishing data out to followers from the leader node. Aeron-Raft decouples these concerns into two different types of message. Regular Aeron messages are used for publishing data from leaders to followers whilst a separate heartbeat message is used for heartbeating.

Indexes and Positions
---------------------

The raft paper describes log messages in terms of their index. Aeron identifies messages in an Aeron log by position. Since this Raft implementation uses aeron as a log framing mechanism it has to be able to map the conceptual log index to an Aeron position. Here's how that works.

Positions are unique for a given Aeron session, and each session is unique to a node. Consequently each node id in Raft terminology has a corresponding Aeron session id for a stream. Nodes keep a mapping of which session id a node id maps to. They can generate this from the heartbeat messages which contain aeron session ids.

Membership Changes
------------------

Currently cluster configuration is static and members cannot be added or removed from the cluster. In future we plan to implement membership changes.
