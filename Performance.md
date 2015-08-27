# Performance results for decimal4j

#### Overview



#### Running the performance benchmarks on your own machine

You can run the complete performance test suite via gradle with
```
gradle jmh
```

**Note:** running the full suite takes approximately 2.5 hours!

You can also run a single test as follows:

1. Compile the jmh-jar file:
```
gradle jmhJar
```

2. Run a single test from your IDE, e.g. 
```
java org.decimal4j.jmh.AddBenchmark
```