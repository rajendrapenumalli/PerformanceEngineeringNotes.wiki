### Java Object Life Cycle
![Objectlifecycle](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/objectlifecycle.png)

#### 1. Dog Object Creation
```
public Dog getDog(){
Dog dog = new Dog(); // creation of Object Dog
return dog;
}

```
#### 2. In Use
```
Dog dog = new Dog();// Here dog is strong reference to Dog Object

....
//Creation of Dog Objects
Dog dog = new Dog();
Dog dog2 = new Dog();
dog = null;// Object refereed by dog directly goes to Unreachable state
}
```






HotSpot JVM includes three types of garbage collectors:
  1. Serial Collector
  1. Parallel Collector
  1. The Mostly Concurrent Collectors

Other JVM garbage collectors are:
  1. C4 (Azul Zing JVM)
  1. Shenandoah
  1. Balanced (IBM J9 JVM)


Three main objectives of garbage collection :
  1. **Mark**: Finding objects which are no longer used.
  1. **Sweep**: Freeing up the memory after those objects.
  1. **Compact**: Compacting the heap

Not all the collectors perform those operations in the same way.

### Comparision of Collectors

![Comparision_of_collectors](https://github.com/rajendrapenumalli/PerformanceTesting_Engineering_Notes/blob/master/Comparision_of_collectors.png)


Three types of GC's:
  1. Minor GC
  1. Major GC
  1. Full GC







### References:
* https://dzone.com/articles/java-version-upgrades-gc-overview