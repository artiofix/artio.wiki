# Installation

In order to install the gateway you'll need to have Agrona, Aeron and Simple Binary Encoding installed.

To track the current FIX Gateway head you'll need to:

```
git clone git@github.com:real-logic/FIX-Gateway.git
cd FIX-Gateway
./gradlew
```

# Configuration/Use

The FIX engine/gateway is deployed as a library which you wrap your own main method around. There is an example of how to configure the gateway for use as a client in the `uk.co.real_logic.client` package of the fix-gateway-samples sub-project, and a server in `uk.co.real_logic.server`.

If you want to use the encoders and decoders from by the FIX Library in order to parse or generate FIX then you should use the generation tool. This can be run as so:

```
java -cp fix-gateway-samples/build/libs/samples.jar-0.1-SNAPSHOT-all.jar uk.co.real_logic.fix_gateway.dictionary.CodecGenerationTool
```

It takes two arguments. The first is the output directory, and the second is the path to the xml dictionary to use to generate the encoders and decoders from.

# Monitoring

Now you've got the gateway up and running its time to monitor whether its performing its job.

## Fix Archive Log

In order to inspect the log of messages produced by the Gateway you should run the ArchivePrinter,
for example:

```
java -cp fix-gateway-samples/build/libs/samples.jar-0.1-SNAPSHOT-all.jar uk.co.real_logic.fix_gateway.logger.ArchivePrinter 0
```

The printer can be configured to  `-Dlogging.dir=/path/to/dir/`

## Monitoring Counters

The FIX Gateway exposes a series of counters monitoring the rate at which:

 * Messages are read from or written to the FIX TCP Connections
 * Sequence numbers increase
 * Errors or exceptions occur.

These counters can be read using the FixStat sample application:

```
java -cp fix-gateway-samples/build/libs/samples.jar-0.1-SNAPSHOT-all.jar uk.co.real_logic.fix_gateway.FixStat
```

If you've configured the gateway to use a different fix counters file then the FixStat program can use the same commandline property, for example: `-Dfix.counters.file=/tmp/fix-initiator/counters`.
