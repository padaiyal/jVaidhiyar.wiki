Enable jFlightRecorder when running a Java application by using the following VM Options: <br>

`-XX:+UnlockCommercialFeatures -XX:+FlightRecorder -XX:StartFlightRecording=duration=<duration>,filename=<jfrFilePath>` <br>

The flag `-XX:+UnlockCommercialFeatures`, because the FlightRecorder is a commercial feature it has to be unlocked to run it. This flag is not needed if you are using OpenJDK (>=8). The option `-XX:+FlightRecorder` enables teh flightRecorder to monitor the Java application. And XX:StartFlightRecording=<option>=<optionValue>,<option2>=<option2Value>...` allows to configure the flightRecorder. The options used above sets the flightRecorder to monitor the java application for a specific duration and output the file to the filePath. To get a list of more available options click [here](https://docs.oracle.com/javacomponents/jmc-5-4/jfr-runtime-guide/comline.htm#JFRUH189).

Download JDK Mission Control to view the contents of the jfrFile.
# Heap information

# Thread information
Open JDK Mission Control and import the jfrFile to view its contents. Thread information can be accessed by clicking on the "Threads" option under the Java Application on the left panel.

# Garbage collection information
Open JDK Mission Control and import the jfrFile. View Garbage Collection Information by selecting on the "Garbage Collections" option under "JVM Internals" on the left panel.