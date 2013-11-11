Describing the Finite State Machine model and how it is implemented in the framework

***

## FSM Example

The best way to understand the Tron FSM framework is to use a simple FSM example that we'll use to understand the framework.  We'll be using the same Task FSM from the SMC example.  Here's the state diagram:

![Task FSM](http://smc.sourceforge.net/Images/SmcTaskMap.png)

The Task's states are:

* Running: the task is actively doing work. The task is allowed to run for a specified time limit.
* Suspended: the task is waiting to run again since it is not yet completed.
* Stopped: the task has either completed running or externally stopped.
* Blocked: the uncompleted task is externally prevented from running again. It will stay in this state until either stopped or unblocked.
* Stopping: the task is cleaning up allocated resources before entering the stop state.
* Deleted: the task is completely stopped and all associated resources returned. The task may now be safely deleted. This is the FSM end state.

The transitions of the FSM are:

* start
* suspend
* done
* unblock
* stop
* block
* delete

## The Finite State Machine

The FSM is defined by a Java interface.  This interface defines the transition methods of the FSM.  So, we create an interface:

    public interface TaskFsm {
        TaskFsm block();
        TaskFsm delete();
        TaskFsm done();
        TaskFsm start(long timeslice);
        TaskFsm stop();
        TaskFsm stopped();
        TaskFsm suspended();
        TaskFsm unblock();
    }

Note that the return type of each transition method is the interface itself.  This is a requirement in the Tron FSM model, as the transition returns the next state transition.

## State Model

In Tron, the states of the finite state machine are represented by Java enumerations.  The use of enumerations has several advantages.  First, the instances of an enumerations are singletons.  This means that the states of the FSM are singletons.  This leads to a very efficient model because we don't have to cons up a bunch of instances to represent the same state.  Because these instances are public and statically accessible, you can use them in == comparisons.  Quite handy.

Java enumerations can also implement interfaces.  This is necessary, as the states of the FSM implement the transition interface of the FSM (e.g. the TaskFsm interface we defined above).  We can thus add methods to the enumeration class.  A little known feature of Java enumerations is that the enumeration instances, themselves, can override and implement methods, specializing their behavior.

Continuing on with the Task FSM, we can define the states of the FSM with an enumeration:

    public enum Task {
        Blocked,
        Deleted,
        Running,
        Stopped,
        Stopping,
        Suspended;
    }
