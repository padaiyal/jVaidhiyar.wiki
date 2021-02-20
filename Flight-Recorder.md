Enable jFlightRecorder when running a Java application by using the following VM Options: <br>
`-XX:+UnlockCommercialFeatures -XX:+FlightRecorder -XX:StartFlightRecording=duration=<durationInSeconds>,filename=<jfrFilePath>`

The above option works for Oracle JDK, if you are using OpenJDK (>=8) remove `-XX:+UnlockCommercialFeatures`

Download JDK Mission Control to view the contents of the jfrFile.
# Heap information

# Thread information
Open JDK Mission Control and import the jfrFile to view its contents. Thread information can be accessed by clicking on the "Threads" option under the Java Application on the left panel.

# Garbage collection information
Open JDK Mission Control and import the jfrFile. View Garbage Collection Information by selecting on the "Garbage Collections" option under "JVM Internals" on the left panel.