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
##### Using heap dump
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
