# Codec Microbenchmarks

## Compilation

In order to compile the microbenchmarks JAR run: `./gradlew benchmarks`

## Running

`fix-gateway-system-tests/build/libs/fix-gateway-system-tests-0.1-SNAPSHOT-benchmarks.jar` is just a standard JMH benchmark jar, so for example to run the stub decoder benchmark run:

```
java -jar ./fix-gateway-system-tests/build/libs/fix-gateway-system-tests-0.1-SNAPSHOT-benchmarks.jar StubDecoderBenchmark
```

