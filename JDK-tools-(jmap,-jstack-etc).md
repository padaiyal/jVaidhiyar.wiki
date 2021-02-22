jStack is a command-line tool that displays stack traces of Java threads for a specific process. It can be used for debugging JVM threads and detect deadlocks. If you are using Windows OS, jStack will not work if `dbgeng.dll` (Debugging tools for Windows) is not installed and 'PATH' environment variable doesn't point to the location of `jvm.dll`.
# Heap information
## jmap [2]
jmap is a tool to print and export information on the JVM memory.
It can be used to generate a heap dump as follows:
```
$ jmap -dump:live,file=<DESTINATION_FILEPATH> <JAVA_PROCESS_ID>
```
The options used in the command are as follows:
* live: If set, it only exports objects that are still referred. This parameter is optional
* file: The destination heap dump file.
* pid: Java process ID.

Other options to get heap information can be found at [2]. <br>
The output would be a .hprof file generated in the destination path provided. <br>
It can be opened with tools like Eclipse Memory Analyzer Tool (MAT) as shown [here](https://www.vogella.com/tutorials/EclipseMemoryAnalyzer/article.html).


# Thread information
## jStack
Find the PID of the running java application to debug and replace it in the following command:<br>
```jstack -l <PID>```

Option `-l` is used print information about thread locks (e.g. deadlocks)

The following thread information is part of the output(without GC data) from the above command:
```
Full thread dump OpenJDK 64-Bit Server VM (14.0.2+12 mixed mode, sharing):

Threads class SMR info:
_java_thread_list=0x00007f020c001e80, length=12, elements={
0x00007f027802b000, 0x00007f0278306000, 0x00007f0278308000, 0x00007f027830e000,
0x00007f0278310000, 0x00007f0278312000, 0x00007f0278314000, 0x00007f0278316000,
0x00007f0278343800, 0x00007f02783b0800, 0x00007f02783b1800, 0x00007f0224001000
}

"main" #1 prio=5 os_prio=0 cpu=171108.55ms elapsed=171.20s allocated=1048K defined_classes=41 tid=0x00007f027802b000 nid=0x36dd7 runnable  [0x00007f027cd33000]
   java.lang.Thread.State: RUNNABLE
	at CpuHogger.work(CpuHogger.java:5)
	at CpuHogger.main(CpuHogger.java:11)

   Locked ownable synchronizers:
	- None

"Reference Handler" #2 daemon prio=10 os_prio=0 cpu=0.11ms elapsed=171.18s allocated=0B defined_classes=0 tid=0x00007f0278306000 nid=0x36dde waiting on condition  [0x00007f0241e7b000]
   java.lang.Thread.State: RUNNABLE
	at java.lang.ref.Reference.waitForReferencePendingList(java.base@14.0.2/Native Method)
	at java.lang.ref.Reference.processPendingReferences(java.base@14.0.2/Reference.java:241)
	at java.lang.ref.Reference$ReferenceHandler.run(java.base@14.0.2/Reference.java:213)

   Locked ownable synchronizers:
	- None

"Finalizer" #3 daemon prio=8 os_prio=0 cpu=0.21ms elapsed=171.18s allocated=0B defined_classes=0 tid=0x00007f0278308000 nid=0x36ddf in Object.wait()  [0x00007f0241d7a000]
   java.lang.Thread.State: WAITING (on object monitor)
	at java.lang.Object.wait(java.base@14.0.2/Native Method)
	- waiting on <0x00000006a15027f0> (a java.lang.ref.ReferenceQueue$Lock)
	at java.lang.ref.ReferenceQueue.remove(java.base@14.0.2/ReferenceQueue.java:155)
	- locked <0x00000006a15027f0> (a java.lang.ref.ReferenceQueue$Lock)
	at java.lang.ref.ReferenceQueue.remove(java.base@14.0.2/ReferenceQueue.java:176)
	at java.lang.ref.Finalizer$FinalizerThread.run(java.base@14.0.2/Finalizer.java:170)

   Locked ownable synchronizers:
	- None

"Signal Dispatcher" #4 daemon prio=9 os_prio=0 cpu=0.35ms elapsed=171.18s allocated=528B defined_classes=0 tid=0x00007f027830e000 nid=0x36de0 runnable  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None

"Service Thread" #5 daemon prio=9 os_prio=0 cpu=0.16ms elapsed=171.18s allocated=0B defined_classes=0 tid=0x00007f0278310000 nid=0x36de1 runnable  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None

"C2 CompilerThread0" #6 daemon prio=9 os_prio=0 cpu=32.63ms elapsed=171.16s allocated=0B defined_classes=0 tid=0x00007f0278312000 nid=0x36de2 waiting on condition  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE
   No compile task

   Locked ownable synchronizers:
	- None

"C1 CompilerThread0" #9 daemon prio=9 os_prio=0 cpu=49.20ms elapsed=171.16s allocated=112B defined_classes=0 tid=0x00007f0278314000 nid=0x36de3 waiting on condition  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE
   No compile task

   Locked ownable synchronizers:
	- None

"Sweeper thread" #10 daemon prio=9 os_prio=0 cpu=1.23ms elapsed=171.16s allocated=0B defined_classes=0 tid=0x00007f0278316000 nid=0x36de4 runnable  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None

"Common-Cleaner" #11 daemon prio=8 os_prio=0 cpu=0.31ms elapsed=171.14s allocated=0B defined_classes=0 tid=0x00007f0278343800 nid=0x36de5 in Object.wait()  [0x00007f0241204000]
   java.lang.Thread.State: TIMED_WAITING (on object monitor)
	at java.lang.Object.wait(java.base@14.0.2/Native Method)
	- waiting on <0x00000006a15440e8> (a java.lang.ref.ReferenceQueue$Lock)
	at java.lang.ref.ReferenceQueue.remove(java.base@14.0.2/ReferenceQueue.java:155)
	- locked <0x00000006a15440e8> (a java.lang.ref.ReferenceQueue$Lock)
	at jdk.internal.ref.CleanerImpl.run(java.base@14.0.2/CleanerImpl.java:148)
	at java.lang.Thread.run(java.base@14.0.2/Thread.java:832)
	at jdk.internal.misc.InnocuousThread.run(java.base@14.0.2/InnocuousThread.java:134)

   Locked ownable synchronizers:
	- None

"Monitor Ctrl-Break" #12 daemon prio=5 os_prio=0 cpu=15.29ms elapsed=171.07s allocated=114K defined_classes=56 tid=0x00007f02783b0800 nid=0x36de9 runnable  [0x00007f0240bda000]
   java.lang.Thread.State: RUNNABLE
	at sun.nio.ch.SocketDispatcher.read0(java.base@14.0.2/Native Method)
	at sun.nio.ch.SocketDispatcher.read(java.base@14.0.2/SocketDispatcher.java:47)
	at sun.nio.ch.NioSocketImpl.tryRead(java.base@14.0.2/NioSocketImpl.java:261)
	at sun.nio.ch.NioSocketImpl.implRead(java.base@14.0.2/NioSocketImpl.java:312)
	at sun.nio.ch.NioSocketImpl.read(java.base@14.0.2/NioSocketImpl.java:350)
	at sun.nio.ch.NioSocketImpl$1.read(java.base@14.0.2/NioSocketImpl.java:803)
	at java.net.Socket$SocketInputStream.read(java.base@14.0.2/Socket.java:982)
	at sun.nio.cs.StreamDecoder.readBytes(java.base@14.0.2/StreamDecoder.java:297)
	at sun.nio.cs.StreamDecoder.implRead(java.base@14.0.2/StreamDecoder.java:339)
	at sun.nio.cs.StreamDecoder.read(java.base@14.0.2/StreamDecoder.java:188)
	- locked <0x00000006a1301880> (a java.io.InputStreamReader)
	at java.io.InputStreamReader.read(java.base@14.0.2/InputStreamReader.java:181)
	at java.io.BufferedReader.fill(java.base@14.0.2/BufferedReader.java:161)
	at java.io.BufferedReader.readLine(java.base@14.0.2/BufferedReader.java:326)
	- locked <0x00000006a1301880> (a java.io.InputStreamReader)
	at java.io.BufferedReader.readLine(java.base@14.0.2/BufferedReader.java:392)
	at com.intellij.rt.execution.application.AppMainV2$1.run(AppMainV2.java:47)

   Locked ownable synchronizers:
	- <0x00000006a14fa548> (a java.util.concurrent.locks.ReentrantLock$NonfairSync)

"Notification Thread" #13 daemon prio=9 os_prio=0 cpu=0.09ms elapsed=171.07s allocated=0B defined_classes=0 tid=0x00007f02783b1800 nid=0x36dea runnable  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None

"Attach Listener" #14 daemon prio=9 os_prio=0 cpu=19.72ms elapsed=170.00s allocated=590K defined_classes=25 tid=0x00007f0224001000 nid=0x36df8 waiting on condition  [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None

"VM Thread" os_prio=0 cpu=9.51ms elapsed=171.19s tid=0x00007f0278303000 nid=0x36ddd runnable  

```

# Garbage collection information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack -l <PID>```
Option `-l` is used print information about thread locks (e.g. deadlocks)

The following GC information is part of the output from the above command:
```
"GC Thread#0" os_prio=0 cpu=0.33ms elapsed=171.20s tid=0x00007f02780b2800 nid=0x36dd8 runnable  

"G1 Main Marker" os_prio=0 cpu=0.06ms elapsed=171.20s tid=0x00007f02780e3000 nid=0x36dd9 runnable  

"G1 Conc#0" os_prio=0 cpu=0.03ms elapsed=171.20s tid=0x00007f02780e5000 nid=0x36dda runnable  

"G1 Refine#0" os_prio=0 cpu=0.09ms elapsed=171.19s tid=0x00007f0278266000 nid=0x36ddb runnable  

"G1 Young RemSet Sampling" os_prio=0 cpu=11.24ms elapsed=171.19s tid=0x00007f0278267800 nid=0x36ddc runnable  
"VM Periodic Task Thread" os_prio=0 cpu=58.72ms elapsed=171.06s tid=0x00007f02783b3800 nid=0x36deb waiting on condition  

JNI global refs: 16, weak refs: 0

```
# References
[1] https://docs.oracle.com/javase/7/docs/technotes/tools/share/jstack.html <br>
[2] https://docs.oracle.com/javase/7/docs/technotes/tools/share/jmap.html