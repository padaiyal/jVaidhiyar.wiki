# Heap information
```
$ jmap -dump:live,format=b,file=<DESTINATION_FILEPATH> <JAVA_PROCESS_ID>
```
The options used in the command are as follows:
* live: if set it only prints objects which have active references and discards the ones that are ready to be garbage collected. This parameter is optional
* format=b: specifies that the dump file will be in binary format. If not set the result is the same
* file: the file where the dump will be written to
* pid: id of the Java process


# Thread information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack <PID>```

# Garbage collection information
## jStack
Find the PID of the running java application and add to the following command:<br>
```jstack <PID>```


# References
[1] https://docs.oracle.com/javase/7/docs/technotes/tools/share/jstack.html