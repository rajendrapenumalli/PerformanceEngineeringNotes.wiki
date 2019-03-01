HotSpot JVM includes three types of garbage collectors:
  1. Serial Collector
  1. Parallel Collector
  1. The Mostly Concurrent Collectors

Three main objectives of garbage collection :
  1. **Mark**: Finding objects which are no longer used.
  1. **Sweep**: Freeing up the memory after those objects.
  1. **Compact**: Compacting the heap

Not all the collectors perform those operations in the same way.

Three types of GC's:
  1. Minor GC
  1. Major GC
  1. Full GC






### References:
* https://dzone.com/articles/java-version-upgrades-gc-overview