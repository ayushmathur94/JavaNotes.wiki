Java Concurrency :

**Thread safety**

Object level locking and class level locking 

wait() , notify(), notifyAll()

Concurrency : 

Java provides multithreading support with the Thread class and an application can create multiple threads executing concurrently.


### Definition of Multithreading
 Multithreading is the process of creating multiple threads in Java Stack Area for executing multiple tasks 
 concurrently to finish their execution in short time by using processor/CPU ideal time effectively. 


### Definition of Thread  
A thread is a stack created in Java Stack Area.<br> It is a lightweight sub process that executes some task. <br>
It is a separate path of execution because each thread runs in a different stack frame. <br>
A process may contain multiple threads. Threads share the process resources but still they execute independently.


### Types of Threads :
 1. Daemon Threads / Service Threads  
 2. Non daemon / User Threads / Custom Threads 



**Daemon Threads :**   
Daemon thread in Java are those threads that runs in the background and mostly created by JVM for performing background tasks
    like Garbage collection and other housekeeping tasks. <br>
    These are low priority threads (in context of JVM). <br>
    They do not prevent the JVM from exiting (even if the daemon thread itself is running) when all the user threads finish their 
    execution. ie. JVM doesn't wait for any daemon thread to finish before exiting.

**User Threads :** <br>
A thread that executes main logic of the project is called non daemon or user thread. <br>
    User Thread or Non-Daemon are designed to execute specific/complex tasks. <br>
    The JVM exits when the last non-daemon thread exits. If the main thread wasn't non-daemon 
    then the JVM would start up and see that there were no non-daemon threads running and would 
    shutdown immediately. So therefore the main thread must be a non-daemon thread. 




## Thread Creation

We can create a thread by <br>
   <b>1.) Extending Thread Class <br>
    <b>2.) Implementing Runnable Interface


### Thread Creation by extending Thread Class

  We create a class that extends the java.lang.Thread Class. <br> This class overrides the run() method
    present in Thread Class. <br> A Thread begins its life inside run() method. <br>We create an object of 
    our class and call start() method to start the execution of a thread. start() method invokes
    run() method on the Thread.
    example (give example)


### Thread Creation by implementing Runnable Interface
   
  We create a new class which implements java.lang.Runnable interface and override run() method. <br>
    Then we instantiate a Thread class object and call start() method on this object.


## Synchronization
   Threads communicates primarily by sharing access to fields and object references fields refers to. This form of communication 
    is extremely efficient, but makes two kinds of errors possible: <b>Thread Interference </b> and <b>Memory Consistency Errors. </b> 
   <br> Multithreaded programs may often come to a situation where multiple threads try to access the same resource and finally produce 
    unforseen results. So, it needs to be made sure by some <b>synchronization</b> constructs (methods/statements/block) that <b>only one thread 
    can access the resource at a given point of time. </b>

   <b> Synchronized blocks/methods in java are marked with synchronized keyword. </b>

 *   If an object is shared by multiple threads, then there is need of synchronization in order to avoid the object's state getting 
      corrupted. Synchronization is needed when Object is mutable(ie can be changed). <br> 
 *   If shared object is immutable or all the threads which share the same object are only reading the object's state not 
      modifying then we don't need to synchronize it. <br>

 Java provides two Synchronization Methodologies : <br>
 <b>1.) Method Synchronization <br>
 <b>2.) Block Synchronization / Statement Synchronization

### Method Synchronization : 
  Synchronized methods enables a simple strategy for preventing the thread interference and memory consistency errors. If an object 
    is visible to more than one threads, all reads or writes to that object's fields are done through the synchronized method.
    <br>It is not possible for two invocations for synchronized methods to interleave. If one thread is executing the synchronized method , 
    all other threads that invoke synchronized method on the same object will have to wait until first thread is done with the object.

### Block Synchronization : 
  All synchronized blocks synchronized on the same object can only have one thread executing inside them at a time. All other threads 
    attempting to enter the synchronized block are blocked until the thread inside synchronized block exits the block.
  <br>  If we only need to execute some subsequent lines of code not all lines of code within a method, then we should synchronize only 
    block of the code within which required lines exists. This way we can ensure that other threads can execute rest of the lines within 
    the same method without any interruption.

### Monitors
  The Synchronization is implemented in Java with a concept called monitors. <br> Only one thread can own a monitor at a given time. 
   <br> When a thread acquires a lock, it is said to have entered the monitor. All other threads attempting to enter the locked monitor 
    will be suspended until the first thread exits the monitor.



### wait() :
   The java.lang.Object.wait() is used to pause the current thread and causes current thread 
     to wait until another thread calls/invokes the notify() or notifyAll() method. <br>
     The current thread must own this object's monitor. The thread releases ownership of  
     this monitor and waits until another thread notifies thread waiting on this object's monitor
     to wake up through a call to the notify() method or notifyAll() method. The thread then waits 
     until it can re-obtain ownership of the monitor and resumes execution.

### notify() : 
   notify() method wakes up a single thread that called wait() on the same object. It wakes up a single thread that is waiting on the 
     object's monitor. If multiple threads are waiting on this object and we use notify() method, then only one thread get the 
     notification /awakened and the remaining thread have to wait for further notification. The choice is arbitrary and occurs at the 
     discretion of the implementation.
     notify() method should only be called by a thread that is the owner of this object's monitor. It should be noted that calling 
     notify() does not actually give up lock on a resource.  It tells a waiting thread that it (the waiting thread) can wake up. 
     However, the lock is not actually given up until the notifier's  synchronized block has completed. So, if a notifier (thread) calls 
     notify() on a resource but the notifier still need to perform 10 seconds of actions on the resource within its synchronized block, 
     the thread that had been waiting will need to wait atleast another 10 seconds for the notifier to release the lock on the object , 
     even though notify() had been called.

### notifyAll()
  notifyAll() mehtod wakes up all the threads that called wait() on the same object. When we use notifyAll() method then multiple 
    threads get the notification but execution of threads will be performed one by one because thread requires lock and only one lock is 
    available for one object. The highest priority thread will run first in most of the situations, though not guaranteed.






---------------------------------------------------------------------------------------
There are two types of threads in an application – user thread and daemon thread. When we start an application, main is the first user thread created and we can create multiple user threads as well as daemon threads. When all the user threads are executed, JVM terminates the program.

**_Daemon thread_**  <br />
Daemon thread is a low priority thread (in context of JVM) that runs in background to perform tasks such as garbage collection (gc) etc., they do not prevent the JVM from exiting (even if the daemon thread itself is running) when all the user threads (non-daemon threads) finish their execution.

We can set different priorities to different Threads but it doesn’t guarantee that higher priority thread will execute first than lower priority thread. Thread scheduler is the part of Operating System implementation and when a Thread is started, it’s execution is controlled by Thread Scheduler and JVM doesn’t have any control on it’s execution.

We can create Threads by either implementing Runnable interface or by extending Thread Class.

Every java application has at least one thread – main thread. Although there are so many other java threads running in background like memory management, system management, signal processing etc. But from application point of view – main is the first java thread and we can create multiple threads from it.

Implementing Runnable is preferred because java supports implementing multiple interfaces. If you extend Thread class, you can’t extend any other classes.

but sometimes we wish that a thread could return some value that we can use.

    Java 5 introduced java.util.concurrent.Callable interface in concurrency package that is similar 
    to Runnable interface but it can return any Object and able to throw Exception.

Java Callable interface use Generic to define the return type of Object. Executors class provide useful methods to execute Java Callable in a thread pool. 

Java Future <br />
Java Callable tasks return java.util.concurrent.Future object. Using Java Future object, we can find out the status of the Callable task and get the returned Object. It provides get() method that can wait for the Callable to finish and then return the result.




Q. How threads communicate with each other ? Implement !! 


Threads communicate in 3 ways:

wait()
notify()
notifyAll()
1) wait() method

Causes current thread to release the lock and wait until either another thread invokes the notify() method or the notifyAll() method for this object, or a specified amount of time has elapsed.

The current thread must own this object's monitor, so it must be called from the synchronized method only otherwise it will throw exception.

2) notify() method

Wakes up a single thread that is waiting on this object's monitor. If any threads are waiting on this object, one of them is chosen to be awakened. The choice is arbitrary and occurs at the discretion of the implementation. Syntax:

public final void notify()

3) notifyAll() method

Wakes up all threads that are waiting on this object's monitor. Syntax:

public final void notifyAll()





<pre>
// Java program to demonstrate inter-thread communication 
// (wait(), join() and notify()) 

import java.util.Scanner; 

public class threadexample 
{ 
	public static void main(String[] args) throws InterruptedException 
	{ 
		final PC pc = new PC(); 

		// Create a thread object that calls pc.produce() 
		Thread t1 = new Thread(new Runnable() 
		{ 
			@Override
			public void run() 
			{ 
				try
				{ 
					pc.produce(); 
				} 
				catch(InterruptedException e) 
				{ 
					e.printStackTrace(); 
				} 
			} 
		}); 

		// Create another thread object that calls 
		// pc.consume() 
		Thread t2 = new Thread(new Runnable() 
		{ 
			@Override
			public void run() 
			{ 
				try
				{ 
					pc.consume(); 
				} 
				catch(InterruptedException e) 
				{ 
					e.printStackTrace(); 
				} 
			} 
		}); 

		// Start both threads 
		t1.start(); 
		t2.start(); 

		// t1 finishes before t2 
		t1.join(); 
		t2.join(); 
	} 

	// PC (Produce Consumer) class with produce() and 
	// consume() methods. 
	public static class PC 
	{ 
		// Prints a string and waits for consume() 
		public void produce()throws InterruptedException 
		{ 
			// synchronized block ensures only one thread 
			// running at a time. 
			synchronized(this) 
			{ 
				System.out.println("producer thread running"); 

				// releases the lock on shared resource 
				wait(); 

				// and waits till some other method invokes notify(). 
				System.out.println("Resumed"); 
			} 
		} 

		// Sleeps for some time and waits for a key press. After key 
		// is pressed, it notifies produce(). 
		public void consume()throws InterruptedException 
		{ 
			// this makes the produce thread to run first. 
			Thread.sleep(1000); 
			Scanner s = new Scanner(System.in); 

			// synchronized block ensures only one thread 
			// running at a time. 
			synchronized(this) 
			{ 
				System.out.println("Waiting for return key."); 
				s.nextLine(); 
				System.out.println("Return key pressed"); 

				// notifies the produce thread that it 
				// can wake up. 
				notify(); 

				// Sleep 
				Thread.sleep(2000); 
			} 
		} 
	} 
} 

</pre>

<pre>
Output
producer thread running
Waiting for return key.
Return key pressed
Resumed
</pre>


As monstrous as it seems, it is a piece of cake if you go through it twice. 

In the main class, a new PC object is created.
It runs produce and consume methods of PC objects using two different threads, namely t1 and t2, and waits for these threads to finish.
Let’s understand how our produce and consume method works. 

First of all, the use of a synchronized block ensures that only one thread at a time runs. Also, since there is a sleep method just at the beginning of consume loop, the producing thread gets a kickstart.
When the wait is called in produce method, it does two things. Firstly it releases the lock it holds on the PC object. Secondly, it makes the produce thread go on a waiting state until all other threads have terminated. It can again acquire a lock on a PC object, and some other method wakes it up by invoking notify or notifyAll on the same object.
Therefore we see that as soon as the wait is called, the control transfers to consume thread, and it prints -“Waiting for return key.”
After we press the return key, consume method invokes notify(). It also does two things- Firstly, unlike wait(), it does not release the lock on shared resources therefore for getting the desired result, it is advised to use notify only at the end of your method. Secondly, it notifies the waiting threads that they can now wake up but only after the current method terminates.
As you might have observed that even after notifying, the control does not immediately pass over to the produce thread. The reason for it is that we have called Thread.sleep() after notify(). We already know that the consume thread is holding a lock on a PC object. Another thread cannot access it until it has released the lock. Hence only after the consume thread finishes its sleep time and after that terminates by itself, the produce thread cannot take back the control.
After a 2 second pause, the program terminates to its completion.
If you are still confused as to why we have used notify in consume thread, try removing it and running your program again, as you must have noticed now that the program never terminates. 

The reason for this is straightforward. When you called to wait on the produce thread, it went on waiting and never terminated. Since a program runs till all its threads have terminated, it runs on and on. 

There is a second way around this problem. You can use a second variant of wait().

</pre>void wait(long timeout)  </pre>
This would make the calling thread sleep only for a time specified. 