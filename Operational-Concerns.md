# Monitoring and Statistical Counters

In order to monitor the progress of Artio in production it's helpful to be aware of a number of counters that are exported from the Artio system. These are exposed via [Aeron's well documented counter mechanism](https://github.com/real-logic/aeron/wiki/Monitoring-and-Debugging). Generally these counters measure failure events. Each class of counter has a type ID associated with it and documented below:

## Engine-wide Counters

Failed Inbound - `10000` - Failed to successfully offer a message on the inbound Aeron stream - ie going from the `FixEngine` to a `FixLibrary`. Rapid increases in this counter indicates `FixLibrary` instances backpressuring the `FixEngine`.

Failed Outbound - `10001` - Failed to successfully offer a message on the outbound Aeron stream - ie going from a `FixLibrary` to the `FixEngine`. Rapid increases in this counter indicates the `FixEngine` backpressuring `FixLibrary` instances.

Failed Replay - `10002` - Failed to successfully offer a message on the replay Aeron stream - ie going from the `Replayer` inside the `FixEngine` to the `Framer`. Rapid increases in this counter indicates `Framer` instances backpressuring the `Replayer` - or possibly a counter-party requesting loads of replay operations.

## Once per FIX connection Counters

Messages Read - `10003` - the number of fully framed FIX messages read off of the TCP connection. This excludes the messages with an invalid checksum value.

Bytes In Buffer - `10004` - the number of bytes that have been queued up ready to be sent, but not sent yet. This number should be 0 for any FIX session that isn't a [Slow Consumer](wiki/Performance-and-Fairness).

Invalid Library Attempts - `10005` - the number of messages, attempted to be sent, that have been ignored because the wrong library sent them. This indicates that a library believes it owns a Session when it actually doesn't.

Sent message sequence number - `10006` - this is the last sent msgSeqNum for a given FIX session.

Received message sequence number - `10007` - this is the last received msgSeqNum for a given FIX session.

# Directory structure and FIX index files vs Aeron Archive log files



# How to backup & manage files

# How to debug the system

