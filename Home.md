# First Project Using C POSIX Thread:
Possible solution to the classic problem of producers / consumers in the variant in which there are C consumers, P producers and an intermediate buffer able to host a finite number of N generic non-zero messages.
The insertion and extraction operations can be performed using both blocking and non-blocking functions.
This solution contains many tests to verify that all flows work correctly.

## Technologies:
* **C POSIX Thread** on **Linux** using the **mutexes** and the **semaphore per thread** and using the **CUnit Test**

***
# Second Project Using Java
## Three Parts:
* The first part involves the resolution of a dynamic and universal parallel decomposition problem using directly the Lightweight Executable Framework provided by the java.util.concurrent package, and relative unit testing
* The second part foresees the resolution of a variant of the same problem with an additional constraint on the occupation of memory
* The third part plans to write a solution using the Framework Fork / Join

Each part is measured in terms of execution times and the calculation of the speed-up which are performed automatically.

## Technologies & Techniques:
* Java
* Lightwei Executable Framework
* Work Stealing Technique
* Java.util.concurrent provided by a group of experts led by Doug Lea
* very extensive usage of the java.util.concurrent.CyclicBarrier package

## Asintotic Time & Speed-Up:
With a 4 core and 8 Thread the Speed-Up is even 6.5

![Speed-Up](http://simonececcarelli.altervista.org/concurrentProgramming/speedup.png)