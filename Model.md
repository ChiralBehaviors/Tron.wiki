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

## The Finite State Machine Context

The context of a finite state machine is the object that actually implements the actions taken by the FSM.  Continuing with the Task FSM example, we can define the interface for our TaskModel:

    public interface TaskModel {
        void blockTask();
        void continueTask();
        void releaseResources();
        void startSliceTimer(long timeslice);
        void stopSliceTimer();
        void stopTask();
        void suspendTask();
    }

## Finite State Machine Implementation

Your FSM is implemented by the com.hellblazer.tron.Fsm class.  This class has two type parameters:


* Context
* Transitions

The _Context_ type is the interface or class that you use to implement the actions taken by the FSM, such as the TaskModel.  The _Transitions_ type is the FSM transition interface, for example, the TaskFsm interface that we defined above.

### Creating a Finite State Machine

Creating an FSM is done by the static factory method on the com.hellblazer.tron.Fsm class.  For example:

    TaskModel context = ...;
    Fsm<TaskModel, TaskFsm> fsm = Fsm.construct(context, TaskFsm.class,
                                                Task.Suspended, false);

This factory method takes four arguments:

* fsmContext - the instance to use as the _context_ of the FSM
* transitions - the interface class that defines the transitions interface of the FSM
* initialState - the initial state of the FSM
* sync - a boolean to indicate whether the FSM transitions should be synchronized and thread safe.

When the FSM is created, the instance's current state is the state you passed into this factory method.

## The Fsm Class

The Fsm class defines the following public methods:

    public void enterStartState()
    public Context getContext()
    getCurrentState()
    public Transitions getPreviousState()
    public String getTransition()
    public Transitions getTransitions()
    public Transitions pop()
    public void push(Transitions state)
    public void setCurrentState(Transitions state)
    public void setLog(Logger log)

The _enterStartState()_ method executes the entry action of the initial state of the FSM.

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

### State Transition Model

In Tron, state transitions are implemented as methods.  The return value of the transition method is the next state that the FSM is to transition to.  This is why each transition method returns the FSM interface type.  For example, a simple transition simply returns the next state:

    public TaskFsm unblock() {
        return Suspended;
    }

Here, the next state is the Suspended state of the TaskFsm.

Note that because these are methods, you can do anything you want in the method.  Thus, you can use if/then/else statements to determine what the next state is.  This is how we implement transition guards in Tron:

    public MyFsm readReady(ByteBuffer buffer) {
        if (buffer.hasRemaining) {
            buffer.compact();
            return ReadMessage;
        } else {
            return ProcessMessage;
        }
    }

### Accessing the FSM and the FSM Context

The astute observer will notice that the Java enumeration model, while very efficient and compact, doesn't allow us to create new instances of the enumerations - that is, they're _singletons_.  But we want to make FSM instances that will have instance specific behavior that is defined by that instance's state.  That is, we don't want to have a statically defined state behavior that we can't use in different instances.

Tron gets around this problem by providing static accessor methods on the com.hellblazer.tron.Fsm class:

    public static <Context> Context thisContext()
    public static <Context, Transitions> Fsm<Context, Transitions> thisFsm()

Inside your transition methods, you can access both the _context_ and the current FSM _instance_ that is executing the transition method:

    TaskModel context = Fsm.thisContext();
    Fsm<TaskModel, TaskFsm> fsm = Fsm.thisFsm();

### Implementing the transitions

So how do we implement the FSM?  We do that by implementing the transitions defined on the TaskFsm interface:

    public enum Task implements TaskFsm {
        Blocked,
        Deleted,
        Running,
        Stopped,
        Stopping,
        Suspended;
        
        public TaskFsm block() { return null;}
        public TaskFsm delete() { return null;}
        public TaskFsm done() { return null;}
        public TaskFsm start(long timeslice) { return null;}
        public TaskFsm stop() { return null;}
        public TaskFsm stopped() { return null;}
        public TaskFsm suspended() { return null;}
        public TaskFsm unblock() { return null;}
    }

These methods defined at the top level of the enumeration class are known as the _default_ transitions for the states.  These methods are inherited by each of the enumeration.  Currently, they simply return _null_, which is the _internal loopback_ state transition.  However, each state responds differently to the transition.  So, how do we implement that behavior?

First, we define two static helper methods on the enumeration to give us access to the FSM context:

    private static TaskModel context() {
        TaskModel context = Fsm.thisContext();
        return context;
    }

Of course we could simply repeat this code block whenever we need the FSM context, but this convenience method helps keep our code compact and understandable.

### Entry and Exit Actions

States may define additional methods that are marked either as entry or exit actions.  These actions are executed when the state is entered or exited, respectively.  In Tron, this is done by using the @Entry and @Exit annotations.  For example:

    Running() {
        @Exit
        public void exit() {
            context().stopSliceTimer();
        }
    }

In this example, the **Running** state defines an action to take when the FSM transitions from the **Running** state to another state.  In this example, we make use of the previously defined _context()_ method to send the message to our TaskModel to stop the slice timer.

## Putting It All Together

So, with all that out of the way, lets finish the example. 

To implement the transition behavior for each of states, we simply override the method on that state.  Here's the completed Task state transition implementation:

    public enum Task implements TaskFsm {
        /**
         * the uncompleted task is externally prevented from running again. It will
         * stay in this state until either stopped or unblocked.
         */
        Blocked() {
            /**
             * The task may continue working now. No actions needed.
             */
            @Override
            public TaskFsm unblock() {
                return Suspended;
            }
    
        },
        /**
         * the task is completely stopped and all associated resources returned. The
         * task may now be safely deleted. This is the FSM end state.
         */
        Deleted() {
    
            @Override
            public TaskFsm block() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm delete() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm done() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm start(long timeslice) {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm stop() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm stopped() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm suspended() {
                // internal loopback transition
                return null;
            }
    
            @Override
            public TaskFsm unblock() {
                // internal loopback transition
                return null;
            }
    
        },
        /**
         * the task is actively doing work. The task is allowed to run for a
         * specified time limit.
         */
        Running() {
            @Override
            public TaskFsm block() {
                TaskModel context = context();
                context.blockTask();
                return Blocked;
            }
    
            @Override
            public TaskFsm done() {
                TaskModel context = context();
                context.releaseResources();
                return Stopped;
            }
    
            @Exit
            public void exit() {
                context().stopSliceTimer();
            }
    
            /**
             * Wait for another time slice.
             */
            @Override
            public TaskFsm suspended() {
                TaskModel context = context();
                context.suspendTask();
                return Suspended;
            }
        },
        /**
         * the task has either completed running or externally stopped.
         */
        Stopped() {
    
            @Override
            public TaskFsm stop() {
                return null;
            }
    
        },
        /**
         * the task is cleaning up allocated resources before entering the stop
         * state.
         */
        Stopping {
    
            @Override
            public TaskFsm stop() {
                return null;
            }
    
            @Override
            public TaskFsm stopped() {
                context().releaseResources();
                return Stopped;
            }
    
        },
        /**
         * the task is waiting to run again since it is not yet completed.
         */
        Suspended() {
            @Override
            public TaskFsm block() {
                context().blockTask();
                return Blocked;
            }
    
            /**
             * Time to do more work. The timeslice duration is passed in as a
             * transition argument.
             */
            @Override
            public TaskFsm start(long timeslice) {
                TaskModel context = context();
                context.continueTask();
                context.startSliceTimer(timeslice);
                return Running;
            }
    
        };
    
        private static TaskModel context() {
            TaskModel context = Fsm.thisContext();
            return context;
        }
    
        /**
         * Block is ignored by four of six states. Force the other two states to
         * define this. Note the "nil" end state. This is a loopback transition
         */
        @Override
        public TaskFsm block() {
            return null;
        }
    
        /**
         * All but the Delete state follow this transition. Define it here.
         */
        @Override
        public TaskFsm delete() {
            return Deleted;
        }
    
        @Override
        public TaskFsm done() {
            // ignored by default - internal loopback transition
            return null;
        }
    
        @Override
        public TaskFsm start(long timeslice) {
            // ignored by default - internal loopback transition
            return null;
        }
    
        /**
         * Three states follow this transition, three states ignore. So define the
         * active definition.
         */
        @Override
        public TaskFsm stop() {
            context().stopTask();
            return Stopping;
        }
    
        @Override
        public TaskFsm stopped() {
            // ignored by default - internal loopback transition
            return null;
        }
    
        @Override
        public TaskFsm suspended() {
            // ignored by default - internal loopback transition
            return null;
        }
    
        @Override
        public TaskFsm unblock() {
            // ignored by default - internal loopback transition
            return null;
        }
    }

## Look at the Code

You can find the Task FSM example, and a simple test for it in the Tron codebase:

[Task FSM implementation](https://github.com/Hellblazer/Tron/tree/master/src/test/java/com/hellblazer/tron/examples/task)
[Task FSM Simple Test]
(https://github.com/Hellblazer/Tron/blob/master/src/test/java/com/hellblazer/tron/TestTask.java)