# Introduction
VM options are options/switches passed to the JVM  during the execution of a compiled class. <br>
A list of configurable VM options for Java 8 based JVMs can be found here:
* [Windows](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/java.html#BABDJJFI)
* [Solaris, Unix and OS X](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html#BABDJJFI)

There are 2 ways to specify the VM options: <br>
* **As arguments to the java command.** <br>
  For example:
  ```
  $ java -Xmx4g TestClass
  ```
  This runs the java class file called `TestClass` with an `Xmx` VM option set to `4g`. <br>
  The `Xmx` Vm option is used to configure the maximum allocatable heap memory. <br>

* **As a .vmoptions file.** <br>
  In some cases, the VM options can be found in a file with the `.vmoptions` extension the same directory as the .class or executable file and the same name as the .class/executable file.   <br>
  The required VM options can be specified in the file as follows:
  ```
  -DXmx4g
  ```
  Any changes to the VM options file generally needs to be followed by a restart of the java application.