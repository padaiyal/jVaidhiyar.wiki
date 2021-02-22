# Heap information
## jmap [2]
jmap is a tool to print and export information on the JVM memory.
```
$ jmap -dump:live,file=<DESTINATION_FILEPATH> <JAVA_PROCESS_ID>
```
The options used in the command are as follows:
* live: If set, it only exports objects that are still referred. This parameter is optional
* file: The destination heap dump file.
* pid: Java process ID.

Other options to get heap information can be found at [2]. <br>
The output would be a .hprof file generated in the destination path provided. <br>
It can be opened with tools like Eclipse MAT as shown [here](https://www.vogella.com/tutorials/EclipseMemoryAnalyzer/article.html).

# Thread information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack <PID>```

# Garbage collection information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack <PID>```


# References
[1] https://docs.oracle.com/javase/7/docs/technotes/tools/share/jstack.html <br>
[2] https://docs.oracle.com/javase/7/docs/technotes/tools/share/jmap.html