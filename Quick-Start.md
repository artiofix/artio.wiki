
# Installation

# Configuration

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
