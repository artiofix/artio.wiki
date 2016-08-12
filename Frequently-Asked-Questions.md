### How do I easily see the internal messages and debug things?

You can switch on debug logging by passing the following commandline parameter: `-Dfix.core.debug=true`

### You control the Aeron client in the , so how do I alter its configuration options?

If you want to configure the channel through which the Library and Engine talk to each other then you can set the `aeronChannel` configuration property, if you want more detailed configuration then both the Library and Engine have an `aeronContext` configuration property.

### What are these Engine, Library and Media Driver processes that you refer to?

See the [Key Concepts](wiki/Key-Concepts) page.

### How can I control the replication of messages in a cluster?

In a cluster by default all messages are replicated throughout the cluster. This replication system is a derivative of Raft and provides a linearizable log of the messages.

You can implement a custom `SessionReplicationStrategy` in order to determine on a session-by-session basis whether the messages of a given session are replicated. If a session's messages isn't replicated they will only be sent out by a node that considers itself to be the leader. However because we don't wait for an acknowledgement before reading or writing the non-replicated messages there is no guarantee that a quorum of cluster members consider this node to be the leader.
