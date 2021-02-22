# Memory information
## Get JVM memory usage
### Code
```
// Get the heap or non heap memory info.
ExtendedMemoryUsage extendedMemoryUsage = JvmUtility.getHeapMemoryUsage(); // Or JvmUtility.getNonHeapMemoryUsage()
double memoryUsagePercentage = extendedMemoryUsage.getMemoryUsagePercentage();
long initMemoryInBytes = extendedMemoryUsage.getInit();
long committedMemoryInBytes = extendedMemoryUsage.getCommitted();
long maxMemoryInBytes = extendedMemoryUsage.getMax();
```
### Sample output
```
```


## Generate heap dump
```
// Generate a heap dump.
Path destinationDirectory = ...;
String heapDumpFileName = "heapDump.hprof";
boolean dumpOnlyLiveObjects = false;
JvmUtility.generateHeapDump(
    destinationDirectory,
    heapDumpFileName,
    dumpOnlyLiveObjects
);
```
The output would be a .hprof file generated in the destination path provided.
It can be opened with tools like Eclipse MAT as shown [here](https://www.vogella.com/tutorials/EclipseMemoryAnalyzer/article.html).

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