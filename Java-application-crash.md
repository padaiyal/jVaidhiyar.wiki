Whenever a java application abruptly stops/crashes, it does the following:
* **Outputs a gist of the crash** to STDIO or wherever it is redirected:
  Eg:
  ```
  #
  # A fatal error has been detected by the Java Runtime Environment:
  #
  #  SIGSEGV (0xb) at pc=0x00007f2413ca3a3c, pid=86325, tid=0x00007f24130a3640
  #
  # JRE version: OpenJDK Runtime Environment (8.0_282-b08) (build 1.8.0_282-b08)
  # Java VM: OpenJDK 64-Bit Server VM (25.282-b08 mixed mode linux-amd64 compressed oops)
  # Problematic frame:
  # V  [libjvm.so+0xabaa3c]  Unsafe_SetNativeAddress+0x3c
  #
  # Core dump will be written. Default location: Core dumps may be processed with "/usr/lib/systemd/systemd-coredump %P %u %g %s %t %c %h"  (or dumping to /blabla/bin/core.85573)
  #
  # An error report file with more information is saved as:
  # /blabla/bin/hs_err_pid85573.log
  #
  # If you would like to submit a bug report, please visit:
  #   https://bugreport.java.com/bugreport/crash.jsp
  #
  Aborted (core dumped)
  ```
* **Generates a crash log** whose filename would be something like `hs_err_pidXXXX.log`. The XXXX portion would denote the process ID of the java application that crashed. <br>
By default this file would be present in the same directory as the crashing application. But it can be changed by following the instructions [here](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/felog001.html).<br>
More details on all the information found in the crash log can be found [here](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/felog002.html).