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
...

"VM Thread" os_prio=0 cpu=9.51ms elapsed=171.19s tid=0x00007f0278303000 nid=0x36ddd runnable  

```

# Garbage collection information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack -l <PID>``` <br>
Option `-l` is used print information about thread locks (e.g. deadlocks)

The following GC information is part of the output from the above command:
```
...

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