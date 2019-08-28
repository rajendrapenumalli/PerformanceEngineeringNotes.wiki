### JMX API
* The most basic way to get GC-related information from the running JVM is via the standard JMX API. 

### Two of the most popular JMX clients are:
1. JConsole
1. JVisualVM (with a corresponding plugin installed). 
1. Java Mission Control(JDK version >= 7u40)
1. jstat
1. GC Logs (Enabling GC Logging on Server)
* All above tools are part of the standard JDK distribution, so getting started is easy. 

### GCLog Parsers
1. GCViewer (Open source tool for parsing and analyzing GC log files)

### Profilers
* Three different allocation profilers in action: 
1. hprof      (Bundled with the JDK)
1. JVisualVM
1. AProf. 


### References:
1. https://github.com/chewiebug/GCViewer