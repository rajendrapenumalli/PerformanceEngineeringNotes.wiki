### Java Application Memory Related Issues
* Memory Leaks
* Over Memory Consumption
* High Allocation Rates 
### Tools for above Problems
* Object Histograms: brief snapshot of what is using memory
* Heap Dumps : In depth snapshot of what is using memory
* Allocation Profiling : continuous measurement of what is allocating memory
### Memory Analysis Tool Kits
1. Inspecting JVM
2. Heap Dump : Snapshot of memory used by JVM
3. Memory Profiling
### 1. Inspecting JVM
1. **jps**
   * List all the Java processes
   * CLI tool
   * Ships with jvm
1. Alternative 
   * **ps -ef | grep 'java'**
1. **JvisualVM**
   * GUI and CLI tool

###  **Object Histograms**
   * List of how mach memory is used by different types of objects
   * Essentially it is Heap memory distribution among objects
   * It is just a snapshot
   * Collecting is very fast ,even on production 
   * Low granularity
   * It wont Relation between the objects
   * Tool : **jmap**
   * Command To Capture Object Histogram
       ```
       $ jmap -histo <pid>
       ```
       * **where pid**: is the Java Process Id, whose histogram should be captured 
   * Command To Capture Heapdump
       ```
       $ jmap -dump:live,file=<file-path> <pid>
       ```
       * **where pid**: is the Java Process Id, whose heap dump should be captured 
       * **file-path**: is the file path where heap dump will be written in to.
