# Memory information
## Get JVM memory usage
### Code
```
// Get the heap memory info.
    ExtendedMemoryUsage extendedMemoryUsage = JvmUtility.getHeapMemoryUsage(); // Or JvmUtility.getNonHeapMemoryUsage()
    double memoryUsagePercentage = extendedMemoryUsage.getMemoryUsagePercentage();
    long initMemoryInBytes = extendedMemoryUsage.getInit();
    long committedMemoryInBytes = extendedMemoryUsage.getCommitted();
    long maxMemoryInBytes = extendedMemoryUsage.getMax();

    System.out.println("HEAP MEMORY INFO\n_________________________________________");
    System.out.println("memoryUsage % = " + memoryUsagePercentage);
    System.out.println("initMemoryInBytes % = " + initMemoryInBytes);
    System.out.println("committedMemoryInBytes % = " + committedMemoryInBytes);
    System.out.println("maxMemoryInBytes % = " + maxMemoryInBytes);

    // Get non-heap memory info.
    extendedMemoryUsage = JvmUtility.getNonHeapMemoryUsage();
    memoryUsagePercentage = extendedMemoryUsage.getMemoryUsagePercentage();
    initMemoryInBytes = extendedMemoryUsage.getInit();
    committedMemoryInBytes = extendedMemoryUsage.getCommitted();
    maxMemoryInBytes = extendedMemoryUsage.getMax();

    System.out.println("\n\nNON HEAP MEMORY INFO\n_________________________________________");
    System.out.println("memoryUsage % = " + memoryUsagePercentage);
    System.out.println("initMemoryInBytes % = " + initMemoryInBytes);
    System.out.println("committedMemoryInBytes % = " + committedMemoryInBytes);
    System.out.println("maxMemoryInBytes % = " + maxMemoryInBytes);
```
### Sample output
```
HEAP MEMORY INFO
_________________________________________
memoryUsage % = 0.0013468013468013469
initMemoryInBytes % = 195035136
committedMemoryInBytes % = 195035136
maxMemoryInBytes % = 3114270720


NON HEAP MEMORY INFO
_________________________________________
memoryUsage % = -1.0
initMemoryInBytes % = 7667712
committedMemoryInBytes % = 21823488
maxMemoryInBytes % = -1
```

## Generate heap dump
### Code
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
### Output
The output would be a .hprof file generated in the destination path provided.
It can be opened with tools like Eclipse MAT as shown [here](https://www.vogella.com/tutorials/EclipseMemoryAnalyzer/article.html).

# Thread information
## Code
```
// Get information on JVM threads.
int threadStackDepth = 10;
String commonFormat = "threadName: %s, threadId: %d, state: %s, cpu: %s, allocatedMemoryBytes: %d\n";
ExtendedThreadInfo[] extendedThreadInfos = JvmUtility.getAllExtendedThreadInfo(threadStackDepth);
StringBuilder results = new StringBuilder();
for (ExtendedThreadInfo extendedThreadInfo : extendedThreadInfos) {
   double threadCpuUsage = extendedThreadInfo.getCpuUsage();
   ThreadInfo threadInfo = extendedThreadInfo.getThreadInfo();
   long threadMemoryAllocatedInBytes = extendedThreadInfo.getMemoryAllocatedInBytes();
   String threadPrint = String.format(commonFormat,
       threadInfo.getThreadName(),
       threadInfo.getThreadId(),
       threadInfo.getThreadState().toString(),
       threadCpuUsage,
       threadMemoryAllocatedInBytes
   );
   results.append(threadPrint);
}
System.out.print(results.toString());
```
The `ExtendedThreadInfo` object contains a [ThreadInfo](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.htmlhttps://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html) object which can be used to retrieve more information.

## Sample output
```
threadName: main, threadId: 1, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 7983144
threadName: Reference Handler, threadId: 2, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 0
threadName: Finalizer, threadId: 3, state: WAITING, cpu: -1.0, allocatedMemoryBytes: 0
threadName: Signal Dispatcher, threadId: 4, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 0
threadName: Common-Cleaner, threadId: 11, state: TIMED_WAITING, cpu: -1.0, allocatedMemoryBytes: 0
threadName: Monitor Ctrl-Break, threadId: 12, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 116816
threadName: Notification Thread, threadId: 13, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 0
threadName: pool-1-thread-1, threadId: 15, state: RUNNABLE, cpu: -1.0, allocatedMemoryBytes: 66984
```

# Garbage collection information

## Code
```
String commonFormat = "name: %s, collectionCount: %d, collectionMilliseconds:%d\n";

GarbageCollectionInfo[] gcInfos = JvmUtility.getGarbageCollectionInfo();
StringBuilder results = new StringBuilder();
for (GarbageCollectionInfo gcInfo : gcInfos) {
    String gcPrint = String.format(commonFormat,
        gcInfo.getName(),
        gcInfo.getCollectionCount(),
        gcInfo.getCollectionTime().toMillis()
    );
    results.append(gcPrint);
}
System.out.print(results.toString());

```
## Sample output
```
name: G1 Old Generation, collectionCount: 0, collectionMilliseconds:0
name: G1 Young Generation, collectionCount: 5, collectionMilliseconds:17
```

# VM options

## Code
```
// Get the configured VM options.
JsonArray vmOptions = JvmUtility.getAllVmOptions();
```
## Sample output
```
```