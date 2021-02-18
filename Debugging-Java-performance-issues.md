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

## Introduction - Ranjan

## Target Audience - Ranjan

## JVM memory layout - Silvia
Java Virtual Machine or JVM is responsible for translating Java bytecode into native machine code. JVM is formed by three main components: Class Loader, Runtime Data Area and the Execution Engine. The Class loader is responsible for loading the Java Classes into JVM.  The Runtime Data Area stores all the data that will be used during the execution of the program. And finally, the Execution Engine deals mainly with running the application. In this article, we will focus on the Runtime Data Area or JVM Memory.  The JVM memory  has five sections that store different types of data: Method Area, Heap Area, Stack Memory, PC Register, Native Method Stack.

### Method Area
This part of the JVM memory area stores all the class level data (field types, modifiers, etc.). It is created once the JVM starts and can be configured to be of dynamic or fixed size. As all JVM threads share the same Method Area, it should be designed as thread-safe. For each loaded class, the JVM stores the following information:
* Constant pool which is an ordered set of constants used by the class.
* Class field information including name, type, modifiers.
* Method information including method’s name, return type, the number of parameters and their types, and the modifiers.
* Method’s table to accesses quickly by the JVM
* Class variables
* Reference to class Class

### Heap 
It stores all the objects and instances variables. Unlike other parts of the memory, it is shared by the JVM threads of the same application, which means that if an instance of an object is changed by one thread, the change is viewed across the remaining threads. The size of the Heap can be expanded or shrunk depending on the requirements of the computation. Heap storage may also be cleared by the garbage collector.

The heap may be designed in different ways. For example,  one approach divides the heap into two sections: The handle pool and the object pool. The handle pool contains references to the specific instance data and to the class data. The object pool on the other hand stores instance data. 

### Stack Memory
When a new thread is created, a new Stack is created for that specific thread which means that no threads can share the same stack.  It acts like a last-in-first-out (LIFO). When a new method is called, a new stack frame is pushed onto the stack, and the JVM performs the defined operations. Once the method terminates, the stack frame is popped. The stack frame has three main parts: local variables, operand stack, and frame data.

Local variables are stored as an array whose size is determined at compile time. The size of each entry in the array is determined by the data type. Values of type ‘int’, ‘float’, ‘reference’ and ‘returnAddress’ are stored as one entry.  In the case of ‘byte’, ‘short’ , ‘char’ and ‘boolean’ are first converted to ‘int’ and then loaded into the array. On the other hand  values of type ‘long’ and ‘double’ occupy two entries. All objects are not stored as a reference to their address in the Heap.

The operand stack is a frame that contains a last-in-first-out (LIFO) stack. It is used as a workspace that stores intermediate operations. If a value is pushed into the operand stack, that value can be popped and used. 

The frame data supports constant pool resolution associated with the class the method being called belongs to,  successful method return and exception dispatch. The reference to a constant pool entry does not directly reference the physical address of the entry but rather it is a symbolic reference, which means it uses an index of the CONSTANT_Class_info. The frame data also needs to support the termination of the method, either if it completes successfully or throws an exception. If a method completes without error, the JVM needs to get the stack frame of the invoking method, and if there's a returning value, that value needs to be pushed to the operand stack of the invoking method. To support JVM with exception dispatch, the data frame stores a reference to the exception table.

### PC Register or Program Counter Register
It is used to store the application instructions. Each time a new JVM thread is created, it is assigned a new PC Register. This section of the JVM memory does not contain any references to native methods, instead those are located in the Native Method Stacks.

### Native Method Stacks
Stores Native method data. Native methods are methods that are written in a language other than Java, like C orc C++. When a thread calls a Java method, it uses the Java stack, but if it invokes a native method, it uses the Native Method Stacks. The stacks behave differently depending on the language used. If the native method uses a C-linkage model, then C stacks are used.


## Garbage Collection in Java - Silvia

### Types of garbage collectors - Silvia

## Not so perfect application

### Scenario 1 - CPU hogger thread/s.  - Silvia
#### Symptoms
#### Triage process
##### Using jStack
##### Using jVisualVM
##### Using jFlightRecorder
##### Using jVaidhiyar
##### Additional approaches.
#### Problem in code
```
```
#### Remediation steps


### Scenario 2 - Heap hogger thread/s. - Ranjan
#### Symptoms
#### Triage process
##### Using jStack
##### Using jMap
##### Using jVisualVM
##### Using jFlightRecorder
##### Using jVaidhiyar
##### Additional approaches.
#### Problem in code
```
```
#### Remediation steps


### Scenario 3 - High GC activity. - Silvia
#### Symptoms
#### Triage process
##### Using jStack
##### Using jMap
##### Using jVisualVM
##### Using jFlightRecorder
##### Using VM options
##### Using jVaidhiyar
##### Additional approaches.
#### Problem in code
```
```
#### Remediation steps

### Scenario 4 - Application crash. - Ranjan
#### Symptoms
#### Triage process
##### Using crash logs
##### Using VM Options
##### Using OS logs
##### Using jStack
##### Using jMap
##### Using jVisualVM
##### Using jFlightRecorder
##### Using VM options
##### Using jVaidhiyar
##### Additional approaches.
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