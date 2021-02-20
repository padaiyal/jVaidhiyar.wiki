# Heap information


# Thread information
To retrieve Thread information you can use the following code:
```
// Get information on JVM threads.
int threadStackDepth = 10;
ExtendedThreadInfo[] extendedThreadInfos = JvmUtility.getAllExtendedThreadInfo(threadStackDepth);
double threadCpuUsage = extendedThreadInfos[0].getCpuUsage();
ThreadInfo threadInfo = extendedThreadInfos[0].getThreadInfo();
long threadMemoryAllocatedInBytes = extendedThreadInfos[0].getMemoryAllocatedInBytes();
```

# Garbage collection information

## Get information on the latest garbage collection.
To get Garbage Collector Information use the following Java code:
```
GarbageCollectionInfo[] gcInfos = JvmUtility.getGarbageCollectionInfo();
```
The GarbageCollectionInfo object stores information about the GC including its name, the number of garbage collection it has performed and the time it taken to sweep the unused objects.