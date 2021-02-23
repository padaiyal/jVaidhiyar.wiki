* Out of heap memory/High heap memory usage
  * Analyze memory allocated by threads
    * Using jVaidhiyar
  * Generate and analyze heap dumps
    * Using VM options
    * Using jmap
    * Using jVaidhiyar
  * Increase minimum/maximum heap size
    * Using VM Options
  * Analyze GC activity
    * Using jVaidhiyar
    * Using VM Options
  * Change GC if needed
    * Using VM Options

* High CPU usage
  * Analyze thread CPU usages
    * Using jVaidhiyar
  * Analyze thread dumps
    * Using jstack
    * Using jVaidhiyar
  * Analyze GC activity
    * Using jVaidhiyar
    * Using VM Options
  * Change GC if needed
    * Using VM Options

* Thread doesn't terminate
  * High heap usage
  * High memory usage
  * Deadlocks
  * Check CPU time
  * Check priority

* Application crashes
  * Out of heap memory

***
# Presentation layout

## Introduction
With heavy advancements in Java, the number and scale of deployments are ever increasing. With such growth, understanding how to debug memory and CPU performance issues related to the java application and JVM are critical to ensure smooth operation. This document will go through performance issue scenarios and provide an overview of tools/scripts/processes to triage and eventually understand the problem to a level where the next step would be to fix it.
We will go through heap dumps, thread dumps, process crash logs etc.

## Target Audience
* Developers who are familiar with Java. 
* Developers who would like to know more about triaging performance issues in java applications.

## JVM memory layout [[9]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)
Java Virtual Machine or JVM is responsible for translating Java bytecode into native machine code and executing it. JVM is formed by three main components: ClassLoader, Runtime Data Area and the Execution Engine. The Class loader is responsible for loading the Java Classes into JVM. The Runtime Data Area stores all the data that will be used during the execution of the program. And finally, the Execution Engine deals mainly with running the application. In this article, we will focus on the Runtime Data Area or JVM Memory. The JVM memory has five sections that store different data: Method Area, Heap Area, Stack Memory, PC Register, Native Method Stack.

![JVM structure](https://user-images.githubusercontent.com/24996365/108635626-4e02a780-744e-11eb-972e-eaf856b58699.jpg)

### Program Counter (PC) Register [[3]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)
It is used to store the address of the instruction being executed. Each JVM thread has its own PC Register. This section of the JVM memory does not contain any references to native methods. Instead, those are located in the Native Method Stacks.

### Stack Memory
When a new thread is created, a new Stack is created for that specific thread, meaning that no threads can share the same stack. <br> The stack datastructure uses a last-in-first-out (LIFO) approach. When a new method is called, a new stack frame is pushed onto the stack, and the JVM performs the defined operations. Once the function terminates, the stack frame is popped. The stack frame has three main parts: local variables, operand stack, and frame data.

#### Local variables
Local variables are stored as an array whose size is determined at compile time. The data type determines the size of each entry in the collection. Each entry or slot has a size of 4 bytes.

| Types                      | Entry Size               |
|----------------------------|--------------------------|
| int, float, reference      | One                      |
| byte, short, char, boolean | One after parsing to int |
| long, double               | Two                      |

#### Operand stack
The operand stack is a last-in-first-out (LIFO) stack. It stores the values needed for an intermediate operation, such as local variables and values. Take a look at the following example:
```
int a = 5;
int b = 4;
int c = a + b;
```
The above code generates the following bytecode:
```
0: iconst_1
1: istore_0
2: iconst_2
3: istore_1
4: iload_0
5: iload_1
6: iadd
7: istore_2
```
Lines 0 to 3 initializes `a` and `b`. In lines 4 and 5, the thread gets and pushs the values 5 and 4 into the operand stack, The `iadd` pops the two values, adds them together and pushes them back to the operand stack. Line 7 tells the thread to store the result in `c`.

#### Frame data
The frame data contains symbolic references to the constant pool and the Exception table [[9]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). The exception table stores the information for each exception that the application throws, its type, a range that specifies lines where the program can throw an error, and the target (line) that can handle the exception [[18]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

### Native Method Stacks [[9]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)
Stores Native method data. Native methods are methods that are written in a language other than Java, like C or C++. When a thread calls a Java method, it uses the Java stack, but if it invokes a native method, it uses the Native Method Stacks. The stacks behave differently depending on the language used. If the native method uses a `C-linkage model`, then C stacks are used.

### Method Area
This part of the JVM memory area stores all the class-level data (field types, modifiers, method code, etc.). It is created once the JVM starts and can be configured to be of dynamic or fixed size. It is shared by the same thread and stored in the heap [[3]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). For each loaded Class, the JVM stores the following information:
* The constant pool is an ordered set of constants used by the Class. A table represents it with three columns. The first column stores an index, the second column contains the type (e.g. Integer, Class, Utf8, MethodRef, FieldRef, etc.), and the third includes the value (String or numeric literal, or a reference).
* Class field information including name, type, modifiers.
* Method information including the method's name, return type, the number of parameters and their types, and the modifiers.
* Class variables [[9]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)

### Heap 
It stores all the objects and instance variables. Unlike other parts of the memory, it is shared by the JVM threads of the same application. If a Class instance is changed by one thread, the change is viewed across the remaining threads. The size of the heap can be expanded or shrunk depending on the requirements of the computation. The garbage collector or GC generally works in this section by clearing unused objects [[3]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

![Heap layout](https://user-images.githubusercontent.com/24996365/108635625-4d6a1100-744e-11eb-8496-6cd0d847291b.PNG)

In Oracle Hotspot VM and OpenJDK VM, the heap is divided into three sections:
* **Young generation**: This is where the newly created objects are stored. It is divided into three other sections:
     * Eden: is the largest region, and it is where all newly created objects are stored. 
     ** Survivor spaces: There are two survivor spaces. They store objects that survived the garbage collection in the `Eden` region. One of the survivor spaces is always empty. During each GC cycle all the surviving objects from the `young generation` are moved into the empty survivor space. 
* **Old generation**: This is where objects which have survived several garbage collection cycles are stored [[10]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).
* **Permanent generation (<= JDK7) and metaspace (>=JDK8)**: This is where class information is stored. It is equal to the Method Area [[1]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). The main difference between `permanent generation` and `metaspace` is that `permanent generation` had a maximum fixed size which caused an `OutOfMemoryError`. So it was replaced with metaspace which can be resized during runtime.

Every time an object survives a GC iteration, the object has aged and based on its age, GC moves them up or promotes them to the next region or generation. From `Eden`, it moves to one of the survivor spaces, and from the survivor spaces the object can be transferred to the `old generation` where it will remain until it is no longer referenced [[10]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). Dividing the heap into generations comes from Ungar's statement: "Most objects die young" [[16]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). Therefore, having a section in the heap where most of the objects will need to be deallocated improves the GC's performance as it won't need to look into the entire heap to find objects to deallocate.

## Garbage Collection

The Garbage Collection is an automatic process which main task is to free up the memory used by objects no longer used by an application. It also may move the instance to reduce heap fragmentation. **Heap fragmentation** occurs when the GC deallocates non-contiguous memory within the heap, which means free memory "sprinkled" around. Heap fragmentation prevents some objects from being allocated even though there is enough total space to store them. That is because there is not enough contiguous memory to hold the new instance. Preventing GC is done by compacting the used memory. Compacting is triggered differently depending on the GC running in the JVM. Some GC compresses the used memory after every garbage collection, but others compact whenever is needed [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). 

![Memory Fragmentation](https://user-images.githubusercontent.com/24996365/108644382-bbc5c800-747c-11eb-8fea-1522b7985a57.jpg)

In general, every GC triggers a **stop-the-world** pause. Stop-the World pause occurs when the GC freezes all the running Java applications in the JVM so the GC can perform its tasks. The length of this pause depends on the GC algorithm. A longer delay decreases the algorithm's overall performance and increases its latency, so it is essential to reduce the wait time as much as possible. A way to minimize the `stop-the-world` pause is by using Concurrency, which performs some GC tasks while the application threads are running. 

GC has two general steps that it follows to free up unnecessary memory:
* **Marking**: In this phase the GC algorithm identifies all the reachable objects starting from the GC (e.g. local variables, input parameters of the method being executed, static fields, etc.). It traverses all the referenced objects and mark them as "live" [[6]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). Depending on the algorithm used, the marking can be stored within the object as a mark bit, or it can be stored in a MarkBitMap [[8]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)

* **Collecting**: Once marking is done, the GC needs to collect the garbage objects. The approaches vary by GC, but there are three ways they handle the unreferenced data:
    * **Mark and sweep** is the simplest way. After marking the object, it deletes them from memory. Its main disadvantage is that it causes heap fragmentation. 
    * **Mark-sweep-compact**, which solves the issue of heap fragmentation but compacting used memory together. A downside of this is an increase in `stop-the-world` pause length and thus the Java application latency. 
    * **Mark and copy** can be used to reduce the delay. `Mark and copy` work by marking and copying the live objects into another section of the heap. Because the GC can do copying and marking simultaneously, it reduces the `stop-the-world` pause, but it requires more heap memory [[6]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). 

A garbage collector can be named differently depending on the location of the heap it processes:
* **Minor GC**: it occurs in the `young generation`. It is triggered when `Eden` region is almost full. It generates a `stop-the-world` pause so the GC can `mark and copy` the referenced objects from `Eden` to one of the survivor spaces.
* **Major GC**: it occurs in the `old generation`. It is triggered when the `old generation/permanent generation` is full, but can also be started by a minor GC [[5]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). It may also generate a `stop-the-world` pause but the length will depend on the GC algorithm implemented.

It is important to mention that there exist situations in which objects inside the `old generation` reference an object inside `Eden`. The GC deals with this scenario by using remembered sets that keep track of incoming pointers to `Eden`. Each region in the heap stores a remembered set. A card table is a type of remembered set, an array of bytes with each element or "card" pointing to an address in the heap. [[2]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)

### Garbage Collector Algorithms
The following lists show some of the most popular Garbage Collector Algorithms used:

#### Serial Garbage Collector [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)
It is one of the simplest GCs. It is a single-threaded GC, and it will trigger the `stop-the-world` event when it processes the heap. In `young generations`, it uses `mark and copy`, and in `old generations`, it uses mark-sweep-compact. It is useful for single-processor systems, like Docker containers and virtual machines. Add the VM option `-XX:+UseSerialGC` to use this GC .

#### Parallel Garbage Collector [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references)
It is also known as throughput GC is a multithreaded GC, and like the Serial GC, it also triggers a `stop-the-world` event when it processes the heap. During minor GC, it marks and copies the referenced objects from one region to another. In Major GC, it uses mark-sweep-compact with multiple threads. It reduces `stop-the-world` pauses compared to Serial GC, though there is no guarantee that the pauses will be very short compared to the algorithms described below. Add the VM option `-XX:+UseParallelGC` to use this GC.

#### Concurrent Mark Sweep (CMS) Garbage Collector 
It is a concurrent multithreaded GC. It uses `mark and copy` in the `young generation` and `mark and sweep` in the `old generation`. A major flaw of this algorithm is that when the `old generation` is fragmented, it needs to trigger a `stop-the-world` event to compact the `old generation` region, defeating the purpose of concurrent `mark and sweep` [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

Concurrent mark and sweep have six phases:
1. **Initial Mark**: One of the `stop-the-world` events. During this phase, the GC identifies the objects referenced from the `young generation` and the `GC roots`, which are objects that are being referenced by local variables of the currently running method or also static fields.
2. **Concurrent Mark**: During this phase, the algorithm finds all the referenced objects in the `young generation`, starting from the objects identified in the previous step.
3. **Concurrent Preclean**: Whenever the references (unreferenced, referenced by another object, new object,  etc.) were modified by the application, the JVM  mark that area of the heap or "card" as dirty, which lets the GC know that it has to rescan the object and clean the "card." A card can be referenced as dirty if it has a modified bit in the remembered set.
4. **Concurrent Abortable Preclean**: The algorithm continues doing the same thing as the previous phase until an abortion condition, like a specific number of iterations or elapsed time,  has been met. The main objective of this phase is to take as much of the work from the next stage.
5. **Final Remark**: One of the `stop-the-world` events. Since the previous phases were concurrent, the GC may not have detected some changes, so it tries to identify the remaining referenced objects. It usually runs when the `young generation` is as empty as possible.
6. **Concurrent Sweep**: Removes unused objects from the heap[[7]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

CMS has been deprecated since JDK 11 and replaced by G1 as the default GC in OpenJDK JVM and HotspotVM. Its main advantage is that it improves latency, but it has worse throughput than Parallel GC with CPU-bound applications .

Add the VM option `-XX:+UseParNewGC` to use this GC [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

#### G1 or Garbage First Garbage Collector
It is a concurrent multithreaded GC. It is the default collector since JDK 11 replacing CMS, but it has been available since JDK 8 [[12]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). It divides the heap into sections of the same size but maintains the generational concept without a contiguous generation. It makes use of semi concurrent marking, which has five phases:

1. **Initial mark phase**: This is a `stop-the-world` event, where it identifies the root objects. The `young garbage collector` trigger this phase.
2. **Root region scanning phase**: Scans survivor regions from the initial mark to references to `old generation` objects. This step runs concurrently, but the `young garbage collector` can terminate with its `stop-the-world` event.
Concurrent marking: Tries to identify the reachable objects in the heap. This phase runs concurrently.
3. **Remark phase**:  Final identification of the reachable objects. It is a `stop-the-world` event.
4. **Cleanup phase**:  This is a partial `stop-the-world` event. It freezes the running java thread applications when it identifies free regions and regions with garbage objects. This phase runs concurrently after identifying the free regions and adding them to the free list (list to keep track of the areas in memory that are free) [[13]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

In `young generation` regions, it marks the referenced objects concurrently. It moves them up to the survivor space or the `old generation` by copying them from one region to another (with `stop-the-world` event) [[7]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). Unlike the previously described GCs, it does not have a full major GC, rather it collects from both `young and old generation`. The mixed garbage collection, triggered after the marking phase, will collect the `young generation` and a certain number of `old regions`. It has a default value of 8, but you can use the flag `-XX:G1MixedGCCountTarget` to change its value. The chosen regions will be collected based on priority [[13]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). A section with a higher number of unreferenced data has a higher priority than another area with less garbage, and that is why it is called Garbage First [[15]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references). Remembered sets are very useful in this situation where there are more regions to monitor. Due to the importance of reducing the `stop-the-world` event's length, G1 sets its maximum pause time to 200 ms, but this value can be modified by adding `-XX:MaxGCPauseMillis=<newPauseLength>`

Add the VM option `-XX:+UseG1GC` to use this GC [[13]](https://github.com/padaiyal/jVaidhiyar/wiki/Debugging-Java-performance-issues#references).

## Not so perfect application

### Scenario 1 - CPU hogger thread/s.  - Silvia
#### Symptoms
* Java application has lower performance and may also slow down the system.
* System may be unresponsive.
#### Triage process
* Using jStack
    * Generate a [thread dump](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jstack-1) when the CPU usage is high to get more detailed information about thread activity and correlate data to [garbage collector cpu usage](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jstack-1).
* Using jVisualVM 
    * Analyze [threads](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#thread-information) to find the thread that consumes the most CPU and compare the data to [garbage collector activity](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#garbage-collection-information).
* Using jFlightRecorder
    * Retrieve [threads info](https://github.com/padaiyal/jVaidhiyar/wiki/Java-Flight-Recorder) to identify the thread with the most CPU consumption, and correlate the data to [garbage collector activity](https://github.com/padaiyal/jVaidhiyar/wiki/Java-Flight-Recorder).
 
* Using jVaidhiyar
    * Retrieve [threads info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#thread-information) to detect the thread with the highest CPU usage and correlate it to [garbage collector thread activity](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#garbage-collection-information).
#### Trigger code
The following code iterates a number of times and during each iteration it increases the value of the counter by 1 and then prints the new value. The large number of iterations provided increases the CPU usage that the program needs to execute and thus hoggers the limited CPU resources available.
```
public class CpuHogger implements Runnable{
  
  private static final long maxIterations = Long.MAX_VALUE;
  
  public static void main(String[] args){
    int maxThreads = 5;
    for (int i = 0; i < maxThreads; i++) {
      Thread cpuHoggerThread = new Thread(new CpuHogger());
      cpuHoggerThread.start();
    }
  }

  @Override
  public void run() {
    int counter = 0;
    for (long i = 0; i < maxIterations; i++) {
      counter++;
    }
  }
}
```
#### Remediation steps
* Add maximum and minimum value for number of max iterations.

### Scenario 2 - Heap hogger thread/s.
#### Symptoms
* Java application memory usage is higher than usual.
* Java application memory usage is close to the maximum allocatable heap memory (Represented by the `Xmx` VM option)
#### Triage process 
* Using jMap
  * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jmap-2) when the memory usage is high to identify threads associated with large objects in memory.
* Using jVisualVM
  * [Analyze threads](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#thread-information) that are running when the [memory usage is high](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#heap-information) to correlate culpable threads with high memory usage.
  * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#heap-information) when the memory usage is high to identify threads associated with large objects in memory.
* Using jFlightRecorder
  * [Analyze heap usage and thread info](https://github.com/padaiyal/jVaidhiyar/wiki/Java-Flight-Recorder) to correlate culpable threads with high memory usage.
* Using jVaidhiyar
  * Analyze [heap info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#get-jvm-memory-usage) and [thread info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar) to correlate culpable threads with high memory usage
  * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#generate-heap-dump) when the memory usage is high to identify threads associated with large objects in memory.
#### Trigger code
```
import java.util.Random;

public class MemoryHogger {
  public static String generateRandomString(int length) {
    Random random = new Random();
    return random.ints(65, 124)
        .limit(length)
        .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
        .toString();
  }

  public static void main(String[] args) {
    // Generates a memory load greater than 32_000_000 * 4 bytes ~128MB.
    String randomString = generateRandomString(32_000_000);
    System.out.println(randomString);
  }
}
```
#### Remediation steps
* Fix the code logic.
* Add hard limits to size of inputs.
* Add hard limits to size of outputs.
* If hard limits aren't possible, add a soft limit after which a warning will be generated.


### Scenario 3 - High GC activity.
#### Symptoms
* Java application will have higher CPU usage as the Garbage Collector may need to work overtime to sweep unused objects from the heap.
* Java application could crash with `java.lang.OutOfMemoryError: Java heap space` if the Garbage Collector is not able to de-allocate more memory what is needed to allocate.

#### Triage process
* Using jStack
    * [Generate thread dump](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jstack-1) to analyze garbage collector activity.
* Using jMap
    * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jmap-2) to see if heap usage is close to the heap size.
* Using jVisualVM
  * [Analyze threads](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#thread-information) that are running when the [memory usage is high](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#heap-information) to correlate culpable threads with high memory usage.
  * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#heap-information) when the [garbage collector activity](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#garbage-collection-information) is high to identify large unused objects.
* Using jFlightRecorder
    * [Analyze heap usage and garbage collector activity](https://github.com/padaiyal/jVaidhiyar/wiki/Java-Flight-Recorder) to correlate culpable large unused objects.
* Using Vaidhiyar
  * [Generate a heap dump](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#generate-heap-dump) and retrieve [garbage collection info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar) to evaluate heap size and memory usage.
#### Trigger code

The following application creates a large number of instances of Number and adds the even Numbers to a list. The huge number of instances created and the size of each of them (~16 Bytes) triggers the Garbage Collector to clean up the unreferenced objects (i.e. odd Numbers) to avoid an `OutOfMemoryError`. 
```
import java.util.ArrayList;
import java.util.List;

public class GcHogger {

  private static class Number {
    Long valueNumeric;
    String valueHex;
    String valueBinary;

    public Number(long numericValue, String valueHex, String valueBinary){
      this.valueNumeric = numericValue;
      this.valueHex = valueHex;
      this.valueBinary = valueBinary;
    }
  }

  public static void run(long maxIterations) {
    List<Number> someNums = new ArrayList<>();
    for (long i = 0; i < maxIterations; i++) {
      //noinspection UnnecessaryBoxing
      Long value = Long.valueOf(i);
      String hex = Long.toHexString(i);
      String binary = Long.toBinaryString(i);
      Number num = new Number(value, hex, binary);
      if (i%5 == 0) {
        someNums.add(num);
      }
    }
  }

  public static void main(String[] args){
    long maxForLoop = 100_000_000;
    run(maxForLoop);
  }
}
```
#### Remediation steps
* Set a maximum limit for the input.
* Change the logic of the code, like remove unnecessary object creation.
* Do not create unnecessary classes, like Number, as Long already has the all the functionality that Number provides.

### Scenario 4 - Application crash.
#### Symptoms
* Java application/service stopped abruptly.
#### Triage process
* Using crash logs
  * [Analyze sections of crash logs](https://github.com/padaiyal/jVaidhiyar/wiki/Java-application-crash) to root cause issue, especially in case of invalid actions that cause the crash, check the thread info to see which threads may be making the call that caused the crash.
* Using jVaidhiyar
  * If it's an `Out of memory` (OOM) error
    * Check for [memory usage](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#get-jvm-memory-usage) and [thread info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#thread-information) trend, identify threads that were running when the memory usage was high.
    * Check [VM options](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#vm-options) and [memory usage info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#get-jvm-memory-usage) to see if the maximum heap size is as per the application requirements.
  * If it's a `GC overhead limit exceeded` error
    * Check the [thread info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#thread-information) trend to see which threads were allocating the most memory. 
    * Check the [GC activity](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#garbage-collection-information) and [thread info](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#thread-information) over time and monitor any logging the application may be doing to identify what is happening right before GC overworks.
##### Additional approaches
#### Problem in code
##### Unsupported action crash [17]
```
import sun.misc.Unsafe;
import java.lang.reflect.Field;

public class Crash extends Thread {
  public static void crash() throws NoSuchFieldException, IllegalAccessException {
    Field f = Unsafe.class.getDeclaredField("theUnsafe");
    f.setAccessible(true);
    Unsafe unsafe = (Unsafe) f.get(null);
    unsafe.putAddress(0, 0);
  }
  public static void main(String[] args) throws NoSuchFieldException, IllegalAccessException {
    crash();
  }
}
```
##### OutOfMemory crash
```
public class MemoryHogger {
  public static String generateRandomString(int length) {
    Random random = new Random();
    return random.ints(65, 124)
        .limit(length)
        .collect(StringBuilder::new, StringBuilder::appendCodePoint, StringBuilder::append)
        .toString();
  }

  public static void main(String[] args) {
    // Generates a memory load greater than 32_000_000 * 4 bytes ~128MB.
    String randomString = generateRandomString(32_000_000);
    System.out.println(randomString);
  }
}
```
#### Remediation steps
* Fix the code logic.
* Add hard limits to size of inputs.
* Add hard limits to size of outputs.
* If hard limits aren't possible, add a soft limit after which a warning will be generated.

## Tools comparison (VM options, jStack, jMap, jVisualVM etc)
|                |JDK (jmap, jstack etc)         |VisualVM                     |Flight Recorder              |jVaidhiyar                   |
|----------------|-------------------------------|-----------------------------|-----------------------------|-----------------------------|
|Thread info     |`'Isn't this fun?'`            |'Isn't this fun?'            |'Isn't this fun?'            |'Isn't this fun?'            |
|Heap info       |`"Isn't this fun?"`            |"Isn't this fun?"            |'Isn't this fun?'            |'Isn't this fun?'            |
|Runtime friendly|`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|'Isn't this fun?'            |'Isn't this fun?'            |

## Questions?
What's the difference between Method Area vs. Permanent Generation/Metaspace?
What is a dirty card? Are bits changed? 

## References
[1] https://blogs.oracle.com/jonthecollector/presenting-the-permanent-generation <br>
[2] https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/g1_gc.html <br>
[3] https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html <br>
[4] https://javarevisited.blogspot.com/2011/05/java-heap-space-memory-size-jvm.html#axzz6n8UE3K7y <br>
[5] https://plumbr.io/blog/garbage-collection/minor-gc-vs-major-gc-vs-full-gc <br>
[6] https://plumbr.io/handbook/garbage-collection-algorithms <br>
[7] https://plumbr.io/handbook/garbage-collection-algorithms-implementations <br>
[8] https://shipilev.net/jvm/diy-gc/ <br>
[9] https://www.artima.com/insidejvm/ed2/jvm.html <br>
[10] https://plumbr.io/handbook/garbage-collection-in-java <br>
[11] https://www.geeksforgeeks.org/jvm-works-jvm-architecture/ <br>
[12] http://ommolketab.ir/aaf-lib/dzdtg33tuzo4y4bd35xg2hmfg3hknl.pdf <br>
[13] https://www.oracle.com/technical-resources/articles/java/g1gc.html <br>
[14] https://www.tutorialspoint.com/operating_system/os_memory_management.htm <br>
[15] https://www.youtube.com/watch?v=trkYGEGT6_w <br>
[16] https://people.cs.umass.edu/~emery/classes/cmpsci691s-fall2004/papers/p157-ungar.pdf <br>
[17] https://stackoverflow.com/a/1378388 <br>
[18] https://www.overops.com/blog/the-surprising-truth-of-java-exceptions-what-is-really-going-on-under-the-hood/ <br>