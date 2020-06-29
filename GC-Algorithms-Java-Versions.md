### Performance goals in regards of Garbage Collection:
1. Latency
1. Throughput
1. Capacity

### Three basic algorithms:
1. Mark-sweep
1. Mark-sweep-compact
1. Mark-copy

### G1-GC Parameters / Tuning
* We need to explicitly enable G1 GC in Java 8
  *  Explicitly set G1 GC in Java 8 if heap > 4G , from Java 9 onward its default
  *  Flag to enable in Java 8: `-XX:+UseG1GC   (Enables G1GC algorithm)`
  * -XX:MaxGCPauseMillis=2000  (  Recommended between 500-2000 ms )
  * -XX:+UseStringDeduplication
  * After Observing the G1 GC logs one can suggest new parameter that might help in efficient memory utilization. 