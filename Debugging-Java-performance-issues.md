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
We will go through heap dumps, thread dumps, process crash logs etc

## Target Audience
* Developers who are familiar with Java. 
* Developers who would like to know more about triaging performance issues in java applications.

## JVM memory layout - Silvia
Java Virtual Machine or JVM is responsible for translating Java bytecode into native machine code. JVM is formed by three main components: ClassLoader, Runtime Data Area and the Execution Engine. The Class loader is responsible for loading the Java Classes into JVM.  The Runtime Data Area stores all the data that will be used during the execution of the program. And finally, the Execution Engine deals mainly with running the application. In this article, we will focus on the Runtime Data Area or JVM Memory.  The JVM memory has five sections that store different data: Method Area, Heap Area, Stack Memory, PC Register, Native Method Stack.

### Method Area
This part of the JVM memory area stores all the class-level data (field types, modifiers, etc.). It is created once the JVM starts and can be configured to be of dynamic or fixed size. As all JVM threads share the same Method Area, it should be designed as thread-safe. For each loaded Class, the JVM stores the following information:
* The constant pool is an ordered set of constants used by the Class.
* Class field information including name, type, modifiers.
* Method information including the method's name, return type, the number of parameters and their types, and the modifiers.
* Method's table to accesses quickly by the JVM
* Class variables
* Reference to class "Class"

### Program Counter (PC) Register
It is used to store the application instructions. Each time a new JVM thread is created, it is assigned a new PC Register. This section of the JVM memory does not contain any references to native methods. Instead, those are located in the Native Method Stacks.

### Heap 
It stores all the objects and instance variables. Unlike other parts of the memory, it is shared by the JVM threads of the same application. If a Class instance is changed by one thread, the change is viewed across the remaining threads. The size of the heap can be expanded or shrunk depending on the requirements of the computation. The garbage collector generally works in this section by clearing unused objects.

The heap can be designed in different ways. For example,  one approach divides the heap into two sections: The handle pool and the object pool. The handle pool contains references to the specific instance data and the class data. The object pool, on the other hand, stores instance data. 

### Stack Memory
When a new thread is created, a new Stack is created for that specific thread, meaning that no threads can share the same stack.  It acts like a last-in-first-out (LIFO). When a new method is called, a new stack frame is pushed onto the stack, and the JVM performs the defined operations. Once the method terminates, the stack frame is popped. The stack frame has three main parts: local variables, operand stack, and frame data.

Local variables are stored as an array whose size is determined at compile time. The data type determines the size of each entry in the array. Values of type 'int,' 'float,' 'reference' and 'returnAddress' are stored as one entry.  In the case of 'byte,' 'short,' 'char' and 'boolean' are first converted to 'int' and then loaded into the array. On the other hand, values of type 'long' and 'double' occupy two entries. All objects are not stored as a reference to their address in the heap.

The operand stack is a frame that contains a last-in-first-out (LIFO) stack. It is used as a workspace that stores intermediate operations. If a value is pushed into the operand stack, that value can be popped and used. 

The frame data supports constant pool resolution associated with the Class the method being called belongs to,  successful method return and exception dispatch. The reference to a constant pool entry is a symbolic reference, which means it uses an index of the CONSTANT_Class_info. The frame data also needs to support the method's termination, either if it completes successfully or throws an exception. If a function completes without error, the JVM needs to get the invoking method's stack frame, and if there's a returning value, that value needs to be pushed to the operand stack of the invoking function. The data frame stores a reference to the exception table to support JVM with exception dispatch. 

### Native Method Stacks
Stores Native method data. Native methods are methods that are written in a language other than Java, like C or C++. When a thread calls a Java method, it uses the Java stack, but if it invokes a native method, it uses the Native Method Stacks. The stacks behave differently depending on the language used. If the native method uses a C-linkage model, then C stacks are used.

## Garbage Collection in Java - Silvia


The Garbage Collection is an automatic process whose main task is to free up the memory used by objects no longer used by an application. It also may move the objects to reduce heap fragmentation. There are seven types of GC: Serial Garbage Collector, Parallel Garbage Collector, Concurrent Mark Sweep Garbage Collector, G1 Garbage Collector, Epsilon Garbage Collector, Z Garbage Collector, and Shenandoah Garbage Collector.

### Types of garbage collectors - Silvia

**Serial Garbage Collector** works by freezing all the running applications threads in the JVM while doing any garbage collection task. This event is called stop-world event. It runs as a single thread. It may not be suitable for a server environment, where there may be multiple requests in a short period. To use this type of Garbage Collector, include the following option `-XX:+UseSerialGC`

**Parallel Garbage Collector** works similarly to the Serial Garbage Collector in the sense that it also stops all runningn JVM threads, but instead of running in a single thread, it uses multiple threads to free up memory. To use this GC, include the following option: `-XX:+UseParallelGC`

**Concurrent Mark Sweep(CMS) Garbage Collector** uses multiple threads that scan the heap to mark instances to delete and then delete them. Unlike Parallel Garbage Collector, it only freezes the application threads when marking the objects as reachable and when there is a change in the heap while doing garbage collection. One of the disadvantages of this algorithm is that it uses more CPU to ensure application data performance. This type of GC has been deprecated since Java9, and it can be replaced with G1 Garbage Collector or Z Garbage Collector.
To use CMS add the option `-XX:+USeParNewGC`

**G1** or **Garbage First Garbage Collector** was created to suit applications running in a multiprocessor system with a large memory space. It divides the heap into different sections of equal size and keeps track of which region has more unreachable objects and collects them first. This GC only triggers the stop-world-event during initial marking of reachable objects and during memory deallocation. To use G1, add option `-XX:+UseG1GC`

**Epsilon Garbage Collector** is a passive garbage collector, which allocates memory for new objects, but it does not collect any unused objects. When the application runs out of heap space, the JVM terminates. The main goal is to analyze application performance, and it can also be used with very short-lived applications. To use Epsilon, add option `-XX:+UseEpsilonGC`

**Z Garbage Collector** was introduced in JDK11. It provides low latency by running most of its tasks concurrently. It only freezes the running applications to scan thread stack and relocation with a maximum period of 10ms. On average, it pauses the application for 1ms compared to the 200 ms of G1 and Parallel. To achieve low latency, it introduces the concept of coloured pointers and load barriers. Coloured pointers or references are 64-bits of unused space inside the object pointer, and it is used to store metadata that helps with finding, marking, locating and remapping the objects. Load Barrier is used when an object is loaded from the heap. Its main task is to check if the reference has a "bad" colour. To use this collector, add the option `-XX:+UseZGC`

**Shenandoah Garbage Collector** was introduced in JDK 12. Shenandoah reduces the pause time of the running application threads by performing more Garbage Collection tasks concurrently. Like CMS and G1, Shenandoah performs concurrent marking, but unlike them, it also adds concurrent compaction. It uses memory regions to manage the garbage objects and live objects. It makes use of forwarding pointers of every heap object and uses it to control the access to those objects. This feature makes concurrent compaction easier, but it also increases the size of the memory needed to run the GC. To use this collector, add the option `-XX:+UseShenanodoahC`


## Not so perfect application

### Scenario 1 - CPU hogger thread/s.  - Silvia
#### Symptoms
* Java application has lower performance and may also slow down the system.
* System may be unresponsive.
#### Triage process
* [Using jStack](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jstack)
* [Using jVisualVM](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#thread-information)
* [Using jFlightRecorder](https://github.com/padaiyal/jVaidhiyar/wiki/Flight-Recorder#thread-information)
* [Using jVaidhiyar](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#thread-information)
### Additional approaches
#### Trigger code
The following code iterates a number of times and during each iteration it increases the value of the counter by 1 and then prints the new value. The large number of iterations provided increases the CPU usage that the program needs to execute and thus hoggers the limited CPU resources available.
```
public class CpuHogger{
  public static void work(long maxIterations) {
    int counter = 0;
    for (long i = 0; i < maxIterations; i++) {
      counter++;
      System.out.println(counter);
    }
  }
  public static void main(String[] args){
    long maxIterations = Long.MAX_VALUE;
    work(maxIterations);
  }
}
```
#### Remediation steps
* Add maximum and minimum value for numeric input.

### Scenario 2 - Heap hogger thread/s. - Ranjan
#### Symptoms
* Java application memory usage is higher than usual.
* Java application memory usage is close to the maximum alloccatable heap memory (Represented by the `Xmx` VM option)
#### Triage process
* Using jStack
* Using jMap
* Using jVisualVM
* Using jFlightRecorder
* Using jVaidhiyar
### Additional approaches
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


### Scenario 3 - High GC activity. - Silvia
#### Symptoms
* Java application will have higher CPU usage as the Garbage Collector may need to work overtime to sweep unused objects from the heap.
* Java application could crash with `java.lang.OutOfMemoryError: Java heap space` if the Garbage Collector is not able to deallocate more memory than it has to allocate.

#### Triage process
* [Using jStack](https://github.com/padaiyal/jVaidhiyar/wiki/JDK-tools-(jmap,-jstack-etc)#jstack-1)
* [Using jVisualVM](https://github.com/padaiyal/jVaidhiyar/wiki/VisualVM#garbage-collection-information)
* [Using jFlightRecorder](https://github.com/padaiyal/jVaidhiyar/wiki/Flight-Recorder#garbage-collection-information)
* [Using Vaidhiyar](https://github.com/padaiyal/jVaidhiyar/wiki/jVaidhiyar#garbage-collection-information)
### Additional approaches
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
      if (i%2 == 0) {
        someNums.add(num);
      }
    }
  }

  public static void main(String[] args){
    long maxForLoop = Long.MAX_VALUE;
    run(maxForLoop);
  }
}
```
#### Remediation steps
* Set a maximum limit for the input.
* Change the logic of the code, like remove unnecessary object creation.
* Do not create unnecessary classes, like Number, as Long already has the all the functionality that Number provides.

### Scenario 4 - Application crash. - Ranjan
#### Symptoms
* Java application/service stopped abruptly.
#### Triage process
* Using crash logs
* Using VM Options
* Using OS logs
* Using jStack
* Using jMap
* Using jVisualVM
* Using jFlightRecorder
* Using VM options
* Using jVaidhiyar
##### Additional approaches
#### Problem in code
```
```
#### Remediation steps



## Tools comparison (VM options, jStack, jMap, jVisualVM etc)
|                |JDK (jmap, jstack etc)         |VisualVM                     |Flight Recorder              |jVaidhiyar                   |
|----------------|-------------------------------|-----------------------------|-----------------------------|-----------------------------|
|Thread info     |`'Isn't this fun?'`            |'Isn't this fun?'            |'Isn't this fun?'            |'Isn't this fun?'            |
|Heap info       |`"Isn't this fun?"`            |"Isn't this fun?"            |'Isn't this fun?'            |'Isn't this fun?'            |
|Runtime friendly|`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|'Isn't this fun?'            |'Isn't this fun?'            |

## Questions?

## Thank you

## References
1. https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html
2. https://www.artima.com/insidejvm/ed2/jvm.html
3. https://www.opsian.com/blog/javas-new-zgc-is-very-exciting/
4. https://medium.com/@hasithalgamge/seven-types-of-java-garbage-collectors-6297a1418e82
5. https://blogs.oracle.com/javamagazine/understanding-the-jdks-new-superfast-garbage-collectors