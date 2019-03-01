### Java Object Life Cycle

![objectlifecycle](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/objectlifecycle.png)

####  Dog Object Life Cycle 
```

    Dog dog = new Dog(); // creation of Object Dog

    ....
    //Creation of Dog Objects
    Dog dog = new Dog();
    Dog dog2 = new Dog();
    dog = null;// Object refereed by dog directly goes to Unreachable state
    }

```
#### Java Runtime Memory
Java Runtime Memory split into two parts:
 * Stack (holds data like method local variables,callstack,and Thread-related metadata. smaller size ~1MB).
 * Heap



#### Simple JVM Memory Model



#### Java Memory Architecture (Java Memory Model)
![JavaMemoryModel](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/JavaMemoryModel.jpg)



#### Performance goals in regards of Garbage Collection:
  1. Latency
  1. Throughput
  1. Capacity

#### JVM Behavior in Under Different Memory Pressures:
  1. Fast memory usage growth.
  1. Medium memory usage growth.
  1. Slow memory usage growth.

#### Java Memory Pools



#### HotSpot JVM includes three types of garbage collectors:
  1. Serial Collector
  1. Parallel Collector
  1. The Mostly Concurrent Collectors

#### Other JVM garbage collectors are:
  1. C4 (Azul Zing JVM)
  1. Shenandoah
  1. Balanced (IBM J9 JVM)

#### Five widely used garbage collector solutions for OpenJDK:
  1. G1
  1. Parallel
  1. ConcMarkSweep (CMS)
  1. Serial
  1. Shenandoah

#### JVM Options by GC Type
![Option_In_GC_Types](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/Option_In_GC_Types.png)

#### Three main objectives of garbage collection :
  1. **Mark**: Finding objects which are no longer used.
  1. **Sweep**: Freeing up the memory after those objects.
  1. **Compact**: Compacting the heap

Not all the collectors perform those operations in the same way.

#### Marking Objects
![Java-GC-mark-and-sweep](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/Java-GC-mark-and-sweep.png)

#### Memory Compaction (After Sweeping)
![fragmented-vs-compacted-heap](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/fragmented-vs-compacted-heap.png)



### Comparision of Collectors

![Comparision_of_collectors](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/Comparision_of_collectors.png)


#### Three types of GC's:
  1. Minor GC
  1. Major GC
  1. Full GC

![GCTypes](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/GCTypes.png)


#### GenerationalGC
![GenerationalGC](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/GenerationalGC.gif)

#### JVM Arguments

#### How to Pass arguments for JVM
java -jar -DmyProp="Hello World" myProgram.jar

#### Distinct categories (-X,-XX,-D) of JVM arguments  :
1. Standard Options (-D but not only):
    These are the most commonly used options that are supported by all implementations of the JVM.
    You use -D to specify System properties but most of them don't have any prefix :-verbose, -showversion, and so     for...
2. Non-Standard Options (prefixed with -X)
    These options are general purpose options that are specific to the Java HotSpot Virtual Machine.
    For example : -Xmssize, -Xmxsize
3. Advanced Runtime Options (prefixed with -XX)
    These options control the runtime behavior of the Java HotSpot VM.
4. Advanced JIT Compiler Options (prefixed with -XX)
    These options control the dynamic just-in-time (JIT) compilation performed by the Java HotSpot VM.
5. Advanced Serviceability Options (prefixed with -XX)
    These options provide the ability to gather system information and perform extensive debugging.
6. Advanced Garbage Collection Options (prefixed with -XX)
    These options control how garbage collection (GC) is performed by the Java HotSpot VM. 
#### Java <= 7
```
 -server
 -Xms<heap size>[g|m|k] -Xmx<heap size>[g|m|k]
 -XX:PermSize=<perm gen size>[g|m|k] -XX:MaxPermSize=<perm gen size>[g|m|k]
 -Xmn<young size>[g|m|k]
 -XX:SurvivorRatio=<ratio>
 -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled
 -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=<percent>
 -XX:+ScavengeBeforeFullGC -XX:+CMSScavengeBeforeRemark
 -XX:+PrintGCDateStamps -verbose:gc -XX:+PrintGCDetails -Xloggc:"<path to log>"
 -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M
 -Dsun.net.inetaddr.ttl=<TTL in seconds>
 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=<path to dump>`date`.hprof
 -Djava.rmi.server.hostname=<external IP>
 -Dcom.sun.management.jmxremote.port=<port> 
 -Dcom.sun.management.jmxremote.authenticate=false 
 -Dcom.sun.management.jmxremote.ssl=false
```

#### Java >= 8
```
   -server
   -Xms<heap size>[g|m|k] -Xmx<heap size>[g|m|k]
   -XX:MaxMetaspaceSize=<metaspace size>[g|m|k]
   -Xmn<young size>[g|m|k]
   -XX:SurvivorRatio=<ratio>
   -XX:+UseConcMarkSweepGC -XX:+CMSParallelRemarkEnabled
   -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=<percent>
   -XX:+ScavengeBeforeFullGC -XX:+CMSScavengeBeforeRemark
   -XX:+PrintGCDateStamps -verbose:gc -XX:+PrintGCDetails -Xloggc:"<path to log>"
   -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M
   -Dsun.net.inetaddr.ttl=<TTL in seconds>
   -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=<path to dump>`date`.hprof
   -Djava.rmi.server.hostname=<external IP>
   -Dcom.sun.management.jmxremote.port=<port> 
   -Dcom.sun.management.jmxremote.authenticate=false 
   -Dcom.sun.management.jmxremote.ssl=false
```

#### Analyzing GC Tuning Results By Looking At GC Log (Prioritised List)
* Full GC execution time
* Minor GC execution time
* Full GC execution interval
* Minor GC execution interval
* Entire Full GC execution time
* Entire Minor GC execution time
* Entire GC execution time
* Full GC execution times
* Minor GC execution timesl

#### Common Debugging Utilities for Memory Leaks
* Using the jhat Utility
* Creating a Heap Dump
* Obtaining a Heap Histogram on a Running Process
* Obtaining a Heap Histogram at OutOfMemoryError
* Monitoring the Number of Objects Pending Finalization
* Third Party Memory Debuggers

#### Common strategies for Debugging Memory Leak Issues
* Identify Symptoms
* Enable Verbose Garbage Collection
* Enable Profiling
* Analyze the Trace

#### Java Memeory Exceptions Reasons
1. lang.OutOfMemoryError: Java heap space
1. lang.OutOfMemoryError: PermGen space
1. lang.OutOfMemoryError: Kill process or sacrifice child
1. lang.OutOfMemoryError: GC overhead limit exceeded
1. lang.OutOfMemoryError: Metaspace
1. lang.OutOfMemoryError: request bytes. Out of swap space?
1. lang.OutOfMemoryError: unable to create new native thread
1. lang.OutOfMemoryError: Requested array size exceeds VM limit

#### Java Performance Problems
1. DB Pool Configuration
1. Memeory
1. GC Algorithems
1. Concurrency

#### Concurrency Means?
* Concurrency occurs when several computations are executed at the same time.
* Java uses synchronization and locks to manage multi threading.
* But synchronization can cause thread deadlocks, gridlocks and thread pool size issues.

#### Keywords:
* STW -Stop the World
* Latency
* Throughput
* Thread
* Stack
* Heap
* GC Log
* GC Pauses
* GC Algorithems
* GC Root
* Thread Dump
* Heap Dump
* JMX



### References:
* https://dzone.com/articles/java-version-upgrades-gc-overview
* https://www.cubrid.org/blog/how-to-tune-java-garbage-collection
* https://dzone.com/articles/garbage-collection-a-brief-introduction?fromrel=true