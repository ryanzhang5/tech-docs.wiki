## initialization order

(1)static field and static block , super class first, then sub class

(2)normal field and normal block,  super class first, then sub class


the order of constructor calls for a complex object is as follows:


1.The base-class constructor is called. This step is repeated recursively such that the root of the hierarchy is constructed first, followed by the next-derived class, etc., until the most-derived class is reached.

2.Member initializers are called in the order of declaration.

3.The body of the derived-class constructor is called.


Then when you’re in the derived-class constructor, all the members you can access in the base class have been initialized


## Pitfall: "overriding" private methods
```
package polymorphism;
import static net.mindview.util.Print.*;
public class PrivateOverride {
private void f() { print("private f()"); }
public static void main(String[] args) {
PrivateOverride po = new Derived();
po.f();
}
}
class Derived extends PrivateOverride {
public void f() { print("public f()"); }
} /* Output:
private f()
```
You might reasonably expect the output to be "public f( )", but a private method is automatically final, and is also hidden from the derived class. So Derived’s f( ) in this case is a brand new method; it’s not even overloaded, since the base-class version of f( ) isn’t visible in Derived.

The result of this is that only _**non-private methods may be overridde**_n, but you should watch out for the appearance of overriding private methods, which generates no compiler warnings, but doesn’t do what you might expect.

## Pitfall: fields and static methods
_**only ordinary method calls can be polymorphic**_. fields and static methods not support polymorphism

[FieldAccess.java](https://github.com/ryanzhang5/multi-test/blob/master/my-test/src/main/java/thinking/polymorphism/FieldAccess.java)

[StaticPolymorphism.java](https://github.com/ryanzhang5/multi-test/blob/master/my-test/src/main/java/thinking/polymorphism/StaticPolymorphism.java)
## Constructors and polymorphism

_**Constructors are actually static methods, but the static declaration is implicit, you can not explicitly declare static constructor**_

## Behavior of polymorphic methods inside constructors

If you call a dynamically-bound method inside a constructor, the overridden definition for that method is used. 

[PolyConstructors.java](https://github.com/ryanzhang5/multi-test/blob/master/my-test/src/main/java/thinking/polymorphism/PolyConstructors.java)

The actual process of initialization is:

1.The storage allocated for the object is initialized to binary zero before anything else happens.

2.The base-class constructors are called as described previously. At this point, the overridden draw( ) method is called, which discovers a radius value of zero, due to Step 1.

3.Member initializers are called in the order of declaration.

4.The body of the derived-class constructor is called.

## java and javac

javac org/hibernate/annota/RyanTest.java

java org.hibernate.annota.RyanTest
 
 javac -d /home/ryan/target/classes -classpath /home/ryan/target/classes:
 /home/ryan/.m2/repository/org/springframework/spring-core/3.1.1.RELEASE/spring-core-3.1.1.RELEASE.jar:
 /home/ryan/.m2/repository/org/springframework/spring-orm/3.1.1.RELEASE/spring-orm-3.1.1.RELEASE.jar:
 /home/ryan/.m2/repository/org/springframework/spring-beans/3.1.1.RELEASE/spring-beans-3.1.1.RELEASE.jar:
 /home/ryan/.m2/repository/mysql/mysql-connector-java/5.1.20/mysql-connector-java-5.1.20.jar: 
 /home/ryan/src/main/java/org/hibernate/hduo/TeamManagerImpl.java
 
  jar -cvf aaa.jar -C classes/ .
  
 echo Main-class: org.hibernate.annota.RyanTest >main.txt
 jar -cvfm abc.jar main.txt -C classes/ .
 java -jar abc.jar 


## Reference

void testRef(D d){

d.setName("ddddd");//caler's d1 name property will also changed to "ddddd"

d = new D(); // now d and d1 point to different object

}

void caller(){

D d1 = new D();

}

## this

The this keyword—which can be used only inside a non-static method—produces the reference to the object that the method has been called for.
If you call a dynamically-bound method inside a constructor, the overridden definition for that method is used. 

[test code for keyword this](https://github.com/ryanzhang5/multi-test/blob/master/my-test/src/main/java/org/thinking/polymorphism/PolyConstructors.java)


## Type Info

using .class syntax to get a reference to the class doesn't cause initialization. However, Class.forName( ) initializes the class immediately in order to produce the Class reference,

If a static final value is a "compile-time constant," that value can be read without causing the class to be initialized. Making a field static and final, however, does not guarantee this behavior:because it may  be a non-compile-time constant.

forms of RTTI, including:
1. The classic cast; e.g., "(Shape)," which uses RTTI to make sure the cast is correct. This will throw a ClassCastException if you’ve performed a bad cast.
2. The Class object representing the type of your object. The Class object can be queried for useful runtime information.

There’s a third form of RTTI in Java. This is the keyword instanceof, which tells you if an
object is an instance of a particular type

Class.isInstance(Object obj)
Determines if the specified Object is assignment-compatiblewith the object represented by this Class

Class.isAssignableFrom(Class<?> cls)

Determines if the class or interface represented by this Class object is either the same as, or is a superclass or superinterface of, the class or interface represented by the specified Class parameter.

### Class.getDeclaredMethods()  vs Class.getMethods()

getDeclaredMethods Returns an array of Method objects reflecting all the methods declared by the class or interface represented by this Class object. This includes public, protected, default (package) access, and private methods, but excludes inherited methods

getMethods Returns an array containing Method objects reflecting all the public member methods of the class or interface represented by this Class object, including those declared by the class or interface and those inherited from superclasses and superinterfaces.

### Method.setAccessible(boolean flag)

 Set the accessible flag for this object to the indicated boolean value.  A value of true indicates that
 the reflected object should suppress Java language access checking when it is used.  A value of false indicates that the reflected object should enforce Java language access checks.

## Generics

Notice that with a generic class, you must specify the type parameters when you instantiate the class. But with a generic method, you don’t usually have to specify the parameter types,because the compiler can figure that out for you. This is called type argument inference. 


Type inference doesn’t work for anything other than assignment. If you pass the result of a method call such as New.map( ) as an argument to another method, the compiler will not try to perform type inference. Instead it will treat the method call as though the return value is assigned to a variable of type Object.

It is possible to explicitly specify the type in a generic method, although the syntax is rarely needed. To do so, you place the type in angle brackets after the dot and immediately preceding the method name. When calling a method from within the same class, you must use this before the dot, and when working with static methods, you must use the class name before the dot. 

Java generics are implemented using erasure. This means that any specific type information is erased when you use a generic. Inside the generic, the only thing that you know is that you’re using an object. So List<String> and List< Integer> are, in fact, the same type at run time. Both forms are "erased" to their raw type, List. 

## Nio
ByteBuffer.flip(),clear(),rewind()

flip:The _**limit**_ is set to the _**current position**_ and then the _**position**_ is set to _**zero**_.  If the _**mark**_ is defined then it is _**discarded**_.
After a sequence of channel-read or put operations, invoke this method to prepare for a sequence of channel-write or relative get operations.  For example:
     
     
      buf.put(magic);    // Prepend header
      in.read(buf);      // Read data into rest of buffer
      buf.flip();        // Flip buffer
      out.write(buf);    // Write header + data to channel


clear():Clears this buffer.  The _**position**_ is set to _**zero**_, the _**limit**_ is set to the _**capacity**_, and the _**mark**_ is _**discarded**_.
     
Invoke this method before using a sequence of channel-read or put operations to fill this buffer.  For example:
           
      buf.clear();     // Prepare buffer for reading
      in.read(buf);    // Read data


rewind(): Rewinds this buffer.  The _**position**_ is set to _**zero**_ and the _**mark**_ is _**discarded**_.
     
Invoke this method before a sequence of channel-write or get operations, assuming that the limit has already been set appropriately.  For example:
     
     
      out.write(buf);    // Write remaining data
      buf.rewind();      // Rewind buffer
      buf.get(array);    //copy data into array


## Direct vs. non-direct buffers
A byte buffer is either direct or non-direct. Given a direct byte buffer, the Java virtual machine will make a best effort to perform native I/O operations directly upon it. That is, it will attempt to avoid copying the buffer's content to (or from) an intermediate buffer before (or after) each invocation of one of the underlying operating system's native I/O operations.
A direct byte buffer may be created by invoking the allocateDirect factory method of this class. The buffers returned by this method typically have somewhat higher allocation and deallocation costs than non-direct buffers. It is therefore recommended that such buffers be used primarily for large, long-lived buffers that are subject to the underlying system's native 
I/O operations.


## Concurrency
Thread.yield( ) is a suggestion to the thread scheduler that says, "I’ve done the important parts of my cycle and this would be a good time to switch to another task for a while." 

daemon threads will terminate their run( ) methods without executing finally clauses

_**sleep**_ and _**join**_ may be aborted by calling _**interrupt**_( )  _**so a try-catch clause is required to catch InterruptedException**_ . Inside the catch clause, the interruption is reported, along with the value of .When another thread calls interrupt( ) on this thread, a flag is set to indicate that the thread has been interrupted. However, _**this flag is cleared when the exception is caught**_, so isInterrupted( ) will always be false inside the catch clause. The flag is used for other situations where a thread may examine its interrupted state apart from the exception.

_**synchronized method a() call un-synchronized method b(),calling thread still hold that lock during that process ,that lock will release until call thread leave a()**_

_**If a task is in a call to one of the synchronized methods, all other tasks are blocked from entering any of the synchronized methods of that object until the first task returns from its call**_

In general, when you are using synchronized, there is less code to write, and the opportunity for user error is greatly reduced, so you’ll usually only use the explicit Lock objects when you’re solving special problems. For example, with the synchronized keyword, you can’t try and fail to acquire a lock, or try to acquire a lock for a certain amount of time and then give up—to do this, you must use the concurrent library

When you are using Lock objects, it is important to internalize the idiom shown here: Right after the call to lock( ), you must place a try-finally statement with unlock( ) in the finally clause—this is the only way to guarantee that the lock is always released. Note that the return statement must occur inside the try clause to ensure that the unlock( ) doesn’t happen too early and expose the data to a second task.

`private int i = 0;
public int getValue() { return i; }
private synchronized void evenIncrement() { i++; i++; }`


Although return i is indeed an atomic operation, the lack of synchronization allows the value to be read while the object is in an unstable intermediate state. On top of this, since i is also not volatile, there will be visibility problems. Both getValue( ) and evenIncrement( ) must be synchronized.The atomic operations that are supposed to be safe are the reading and assignment of primitives. 

###Thread states
A thread can be in any one of four states:

_**New**_: A thread remains in this state only momentarily, as it is being created. It allocates any necessary system resources and performs initialization. At this point it becomes eligible to receive CPU time. The scheduler will then transition this thread to the runnable or blocked state.

_**Runnable**_: This means that a thread can be run when the time-slicing mechanism has CPU cycles available for the thread. Thus, the thread might or might not be running at any moment, but there’s nothing to prevent it from being run if the scheduler can arrange it. That is, it’s not dead or blocked.

_**Blocked**_: The thread can be run, but something prevents it. While a thread is in the blocked state, the scheduler will simply skip it and not give it any CPU time. Until a thread reenters the runnable state, it won't perform any operations.

_**Dead**_: A thread in the dead or terminated state is no longer schedulable and will not receive any CPU time. Its task is completed, and it is no longer runnable. One way for a task to die is by returning from its
###Becoming blocked
A task can become blocked for the following reasons:

(1)You’ve put the task to sleep by calling sleep(milliseconds), in which case it will not be run for the specified time.

(2)You've suspended the execution of the thread with wait( ). It will not become runnable again until the thread gets the notify( ) or notifyAll( ) message (or the equivalent signal( ) or signalAll( ) for the Java SE5 java.util.concurrent library tools). We’ll examine these in a later section.

(3)The task is waiting for some I/O to complete.

(4)The task is trying to call a synchronized method on another object, and that object’s lock is not available because it has already been acquired by another task.

### Terminating task

**public _static_ native void sleep(long millis)**


**public final void join() throws InterruptedException **

**public  void interrupt()**;

***

If this thread is blocked in an invocation of the wait(), wait(long, int) methods of the Object class, or of the join(),join(long),join(long, int),sleep(long), or sleep(long, int), methods of this class, then its interrupt status will be cleared and it will receive an InterruptedException.
     
If this thread is blocked in an I/O operation upon an java.nio.channels.InterruptibleChannel then the channel will be closed, the thread's interrupt status will be set, and the thread will receive a java.nio.channels.ClosedByInterruptException.
     
If this thread is blocked in a java.nio.channels.Selector then the thread's interrupt status will be set and it will return immediately from the selection operation, possibly with a non-zero value, just as if the selector's wakeup method were invoked.
     
If none of the previous conditions hold then this thread's interrupt status will be set.
     
***

**public _static_ boolean interrupted()**;//interrupted status cleared 

**public boolean isInterrupted()**;//interruted status not clear

If you call shutdownNow( ) on an Executor, it will send an interrupt( ) call to each of the threads it has started. However, there are times when you may want to only interrupt a single task. If you’re using Executors, you can hold on to the context of a task when you start it by calling submit( ) instead of execute( ). submit( ) returns a generic Future<?>, with an unspecified parameter because you won’t ever call get( ) on it—the point of holding this kind of Future is that you can call cancel( ) on it and thus use it to interrupt a particular task. If you pass true to cancel( ), it has permission to call interrupt( ) on that thread in order to stop it; thus cancel( ) is a way to interrupt individual threads started with an Executor.

SleepBlock is an example of interruptible blocking, whereas IOBlocked and SynchronizedBlocked are uninterruptible blocking.

_**I/O and waiting on a synchronized lock are not interruptible**_

sometimes effective solution to this problem is to close the underlying resource on which the task is blocked.It’s but interesting to note that the interrupt( ) appears when you are closing the Socket but not when closing System.in.
Fortunately, the nio classes introduced in the I/O chapter provide for more civilized interruption of I/O. Blocked nio channels automatically respond to interrupts:

##cooperation between tasks

sleep( ) _**does not**_ release the object lock when it is called, and _**neither does yield( )**_. On the other hand, _**when a task enters a call to wait( ) inside a method(this method should be synchronized,otherwise how  can wait() release object lock that even not acquired), that thread's execution is suspended, and the lock on that object is released**_. Because wait( ) releases the lock, it means that the lock can be acquired by another task, so other synchronized methods in the (now unlocked) object can be called during a wait( ). This is essential, because those other methods are typically what cause the change that makes it interesting for the suspended task to reawaken.

Object.notify() and notifyAll() _**wakes up all threads that are waiting on this object's monitor.the awakened threads will not be able to proceed until current thread relinquished the lock on this object.**_

**the only place you can call wait( ), notify( ), or notifyAll( ) is within a synchronized method or block (sleep( ) can be called within non-synchronized methods since it doesn't manipulate the lock). If you call any of these within a method that’s not synchronized, the program will compile, but when you run it, you'll get an IllegalMonitorStateException with the somewhat nonintuitive message "current thread not owner." This message means that _the task calling wait( ), notify( ), or notifyAll( ) must "own" (acquire) the lock for the object before it can call any of those methods_.**

_**you must surround a wait( ) with a while loop that checks the condition(s) of interest**_. This is important because:

(1)You may have multiple tasks waiting on the same lock for the same reason, and the first task that wakes up might change the situation (even if you don’t do this someone might inherit from your class and do it). If that is the case, this task should be suspended again until its condition of interest changes.

(2)By the time this task awakens from its wait( ), it’s possible that some other task will have changed things such that this task is unable to perform or is uninterested in performing its operation at this time. Again, it should be resuspended by calling wait( ) again.

(3)It’s also possible that tasks could be waiting on your object’s lock for different reasons (in which case you must use notifyAll( )). In this case, you need to check whether you’ve been woken up for the right reason, and if not, call wait( ) again.
















### Missed Signals

notification is not “sticky”—if thread A notifies on a condition queue and thread B subsequently waits on that same condition queue, B does not immediately wake up.

When two threads are coordinated using notify( )/wait( ) or notifyAll( )/wait( ), it’s possible to miss a signal. Suppose T1 is a thread that notifies T2, and that the two threads are implemented using the following (flawed) approach:

T1:
synchronized(sharedMonitor) {

<setup condition for T2>

sharedMonitor.notify();

}

T2:
while(someCondition) {

// Point 1
synchronized(sharedMonitor) {

sharedMonitor.wait();
}
}

The <setup condition for T2> is an action to prevent T2 from calling wait( ), if it hasn’t already.
Assume that T2 evaluates someCondition and finds it true. At Point 1, the thread scheduler might switch to T1. T1 executes its setup, and then calls notify( ). When T2 continues executing, it is too late for T2 to realize that the condition has been changed in the meantime, and it will blindly enter wait( ). The notify( ) will be missed and T2 will wait indefinitely for the signal that was already sent, producing deadlock.
The solution is to prevent the race condition over the someCondition variable. Here is the correct approach 

for T2:
synchronized(sharedMonitor) {

**while(someCondition)**

**sharedMonitor.wait();**

}

Now, if T1 executes first, when control returns back to T2 it will figure out that the condition has changed, and will not enter wait( ). Conversely, if T2 executes first, it will enter wait( ) and later be awakened by T1. Thus, the signal cannot be missed.

**With wait and notify you should always**

* wait based on a condition
* notify which changes the state checked by the wait.


you can solve task cooperation problems using a synchronized queue, java.util.concurrent._**BlockingQueue **_interface, which has a number of standard implementations. You’ll usually use the _**LinkedBlockingQueue**_, which is an unbounded queue; the _**ArrayBlockingQueue**_ has a fixed size, so you can only put so many elements in it before it blocks.and _**SynchronousQueue**_


##[schedule-executor](https://www.ibm.com/developerworks/cn/java/j-lo-taskschedule/)