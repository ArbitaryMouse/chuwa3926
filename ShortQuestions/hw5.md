Answer to Question 2

public class Singleton {
    private static volatile Singleton instance;
    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}

Answer to Question 3

// Create a pool with 10 fixed threads
ExecutorService executor = Executors.newFixedThreadPool(10);

// Submit a task
executor.execute(() -> {
    System.out.println("Task executed by: " + Thread.currentThread().getName());
});

// Always remember to shut it down
executor.shutdown();

Answer to Question 4

Feature,Runnable,Callable<V>
Method Name,run(),call()
Return Value,void (Returns nothing),Returns a result (Generic V)
Exceptions,Cannot throw checked exceptions,Can throw checked exceptions
Usage,Used with Thread or Executor,Used primarily with ExecutorService.submit()

Answer to Question 5

t.start(): This tells the JVM to create a new OS thread, set up a new stack, and then call the run() method in that new thread. It enables asynchronous execution.

t.run(): This is just a regular method call. It executes the code inside the current thread (e.g., the main thread). It is synchronous and does not start a new thread.

Answer to Question 6
Implementing the Runnable interface is generally considered better than extending the Thread class for three main reasons:

Java's Single Inheritance: Since Java only allows a class to extend one parent, extending Thread prevents you from inheriting from any other class. Implementing Runnable leaves your inheritance option open.

Separation of Concerns: Runnable separates the task (the code to run) from the runner (the Thread object). This makes your code cleaner and more modular.

Thread Pooling: Runnable tasks are easily submitted to ExecutorService and thread pools, which is the standard way to handle concurrency in professional environments.

Answer to Question 7
A thread in Java can be in one of the following 6 states (as defined by Thread.State):

NEW: Created but start() hasn't been called.

RUNNABLE: Executing in the JVM (might be waiting for the OS processor).

BLOCKED: Waiting for a monitor lock to enter a synchronized block/method.

WAITING: Waiting indefinitely for another thread to perform a particular action (e.g., Object.wait() or join()).

TIMED_WAITING: Waiting for a specified waiting time (e.g., Thread.sleep(ms) or wait(ms)).

TERMINATED: The thread has completed execution.

Answer to Question 8
Deadlock occurs when two threads are stuck waiting for each other to release a resource.

Demonstration (Deadlock):

public class DeadlockDemo {
    public static void main(String[] args) {
        Object lock1 = new Object();
        Object lock2 = new Object();

        new Thread(() -> {
            synchronized (lock1) {
                try { Thread.sleep(50); } catch (Exception e) {}
                synchronized (lock2) { } // Thread 1 waits for lock2
            }
        }).start();

        new Thread(() -> {
            synchronized (lock2) {
                synchronized (lock1) { } // Thread 2 waits for lock1
            }
        }).start();
    }
}
Resolution:
The simplest way to resolve/prevent deadlock is Lock Ordering. Ensure all threads acquire locks in the exact same order (e.g., always lock1, then lock2).

Answer to Question 9
Threads communicate primarily through Shared Objects and Signaling mechanisms:

Wait/Notify: Using object.wait(), object.notify(), and object.notifyAll() within synchronized blocks.

Condition Variables: Using condition.await() and condition.signal() with ReentrantLock.

Blocking Queues: High-level structures (like ArrayBlockingQueue) where one thread puts data and another takes it, handling the waiting logic automatically.

Volatile Keyword: Ensuring one thread's changes to a flag are immediately visible to others.

Answer to Question 10
The difference lies in what is being locked:

Object Lock: Synchronizes on a specific instance of a class.

Usage: synchronized(this) or a non-static synchronized method.

Effect: Two threads can execute the same method simultaneously if they use different objects.

Class Lock: Synchronizes on the Class object (the blueprint).

Usage: synchronized(Service.class) or a static synchronized method.

Effect: Only one thread can execute that code across all instances of the class at once.

Answer to Question 11
The join() method allows one thread to wait for the completion of another.

If Thread A calls threadB.join(), Thread A will pause (enter WAITING state) and won't continue until Thread B has finished its work.

It is essentially saying: "I can't move forward until you are done."

Answer to Question 12
The yield() method is a "hint" to the thread scheduler.

It tells the JVM: "I'm willing to give up my current use of the CPU so other threads of the same priority can run."

Note: The scheduler is free to ignore this hint. It doesn't put the thread into a blocked or waiting state; the thread remains in the RUNNABLE state and could potentially be picked to run again immediately.