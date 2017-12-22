# Threads
> Enables Context Switching. Supports via Runnable Interface and Thread Class. Class implementing or inheriting needs to provide implementation method for public void run(). To obtain reference to running thread, use Thread.currentThread() static method. 

```// Create a second thread.
class NewThread implements Runnable {
	Thread t;
	NewThread() {
		// Create a new, second thread
		t = new Thread(this, "Demo Thread");
		System.out.println("Child thread: " + t);
		t.start(); // Start the thread
	}
	// This is the entry point for the second thread.
	public void run() {
		try {
			for (int i = 5; i > 0; i--) {
				System.out.println("Child Thread: " + i);
				Thread.sleep(500);
			}
		} catch (InterruptedException e) {
			System.out.println("Child interrupted.");
		}
	}
}
```

**isAlive and join**
>The isAlive( ) method returns true if the thread upon which it is called is still running. It returns false otherwise. Join method waits until the thread on which it is called terminates. Its name comes from the concept of the calling thread waiting until the specified thread joins it. Additional forms of join( ) allow you to specify a maximum amount of time that you want to wait for the specified thread to terminate.
>
```
final boolean isAlive( )
final void join( )
```

**Thread Priorities**
>The value of level must be within the range MIN_PRIORITY and MAX_PRIORITY. Default is 5 (NORM_PRIORITY) and these between 1 and 10
>
**Synchronization**
>Key to synchronization is the concept of the monitor. A monitor is an object that is used
as a mutually exclusive lock. Only one thread can own a monitor at a given time. When a
thread acquires a lock, it is said to have entered the monitor. All other threads attempting to
enter the locked monitor will be suspended until the first thread exits the monitor. These
other threads are said to be waiting for the monitor. A thread that owns a monitor can
reenter the same monitor if it so desires.

* Synchronized Methods
>Syntax: synchronized void call(String msg)

* Synchronized Statement
> Syntax: synchronized(objRef) {
// statements to be synchronized
}

**Interthread Communication**
* wait( ) tells the calling thread to give up the monitor and go to sleep until some other thread enters the same monitor and calls notify( ) or notifyAll( ).
* notify( ) wakes up a thread that called wait( ) on the same object.
* notifyAll( ) wakes up all the threads that called wait( ) on the same object. One of the threads will be granted access.

```> Syntax:
final void wait( ) throws InterruptedException
final void notify( )
final void notify All( )
```

Thread State 
>Thread.State

Value State
>
**BLOCKED** A thread that has suspended execution because it is waiting to acquire a lock.
>
**NEW** A thread that has not begun execution.
>
**RUNNABLE** A thread that either is currently executing or will execute when it gains access to the CPU.
>
**TERMINATED** A thread that has completed execution.
>
**TIMED_WAITING** A thread that has suspended execution for a specified period of time, such as when it has called sleep( ). This state is also entered when a timeout version of wait( ) or join( ) is called.
>
**WAITING** A thread that has suspended execution because it is waiting for some action to occur. For example, it is waiting because of a call to a non-timeout version of wait( ) or join( ).

**ThreadGroup**
ThreadGroup creates a group of threads. It defines these two constructors:
>ThreadGroup(String groupName)
ThreadGroup(ThreadGroup parentOb, String groupName)