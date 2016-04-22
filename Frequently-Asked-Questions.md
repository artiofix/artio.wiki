### How do I easily see the internal messages and debug things?

You can switch on debug logging by passing the following commandline parameter: `-Dfix.core.debug=true`

### You control the Aeron client in the , so how do I alter its configuration options?

If you want to configure the channel through which the Library and Engine talk to each other then you can set the `aeronChannel` configuration property, if you want more detailed configuration then both the Library and Engine have an `aeronContext` configuration property.

### What are these Engine, Library and Media Driver processes that you refer to?

See the [Key Concepts](wiki/Key-Concepts) page.