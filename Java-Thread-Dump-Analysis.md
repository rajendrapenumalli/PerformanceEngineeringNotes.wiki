### Java Thread Dump Analysis
To debug java application performance issues we need to perform thread dump analysis

### Possible Thread Related Issues
* Thread Contention
* DeadLock

### Collecting Thread Dump Using jstack
```
$ jstack -f <pid>
```
 **Sample**:  $ jstack -f 5824