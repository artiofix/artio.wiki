# Performance Principles

Artio follows a number of principles in its code in order to achieve good performance.

*Zero Critical Path Allocation* - in order to avoid GC pauses Artio doesn't allocate objects on critical paths in its codebase. A critical path for example being handling of messages. All its codecs are designed to be reused to minimize allocation of objects. Implementations of specific datatypes (for example the time value representations and `DecimalFloat` class) are designed to be allocation free as well. This doesn't mean that Artio doesn't allocate objects, but it only does so on events that are considered one-off or infrequent, for example receiving an inbound FIX connection.

*Minimal Copying* Artio uses Aeron's `tryClaim` strategy in order to minimise the unnecessary copying of data around. In order to read values out of Bytebuffers the flyweight strategy is extensively used.

*Avoid contended state update and locks* Most application are written with the idea that if there is some state that is shared between different threads that it will be stored in some shared area of memory and locks are used to update that shared state. Artio avoids this, trying to keep as much state as possible accessed and written to by a single thread. Where coordination needs to occur we achieve this through lock-free algorithms and mostly through writing messages into an Aeron stream.

# Back Pressure

Back pressure is an approach to handling situations where consumers of messages take longer to process them than producers do to produce them. Artio applies Aeron's back-pressure model extensively throughout its implementation and API. In a number of places API users are expected to return `io.aeron.logbuffer.ControlledFragmentHandler.Action` instances, in order to control how Artio deals with back pressure. Most of the time you should return `CONTINUE` objects in order to continue processing, however, if you are processing a message and are being being back pressured in your attempt to send another message to the next system then returning an `ABORT` object will enable you to receive this message and retry.

# Slow Consumer support

Artio has a concept of a slow FIX consumer. This is a FIX connection that has started to lag behind its processing of messages and is slow. We detect slowness based upon the processing of messages. When Artio attempts to write a FIX message if it cannot completely write the FIX message to your operating systems' TCP channel then it marks the FIX session as being a slow consumer. More details can be found 
[here](https://github.com/artiofix/artio/wiki/Slow-Consumer).