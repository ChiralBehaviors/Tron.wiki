This page describes the FSM model
***

## Finite State Machine Model

A finite state machine in Tron is defined by a single interface that declares the union of all transitions in the FSM.  This interface is referred to as the _Transitions_ interface for the FSM.  These methods all have the return type of the same _Transitions_ interface where the methods are defined.  For example:

    public interface MyFsm {
       MyFsm transitionA();
       MyFsm transitionB();
       MyFsm transitionC();
    }

Note that because transitions are simply methods, they may take arguments:

    public interface Protocol {
       Protocol readReady(ByteBuffer in);
       Protocol writeReady(ByteBuffer out);
       Protocol accept(SocketChannel channel);
    }

### Finite State Machine Context

Every FSM has a context object that implements the actions of the FSM.  This object is supplied when the FSM instance is created.

### State Model

States are represented in Tron by Java enum singleton instances.  The enclosing enumeration class of these singletons forms a natural grouping of states, forming a nice analog to the [SMC state map](http://smc.sourceforge.net/SmcManual.htm).  The Java enumeration class implements the Fsm _Transitions_ interface:

    public enum State implements MyFsm {
        A, B, C, D;

       public MyFsm transitionA() { return null; }
       public MyFsm transitionB() { return null; }
       public MyFsm transitionC() { return null; }
    }

In the example above, the methods of the MyFsm interface are defined on the enclosing Java enumeration class.  Java enumerations also allow defining methods on the enumeration singleton instances themselves.  Thus, we can specialize transition behavior on the state enum, rather than simply for the entire set of enumeration values.  For example:

    public enum State implements MyFsm {
        A() {
           public MyFsm transitionA() { return B; }
        }, 
        B() {
           public MyFsm transitionA() { return A; }
           public MyFsm transitionB() { return C; }
        }, 
        C() {
           public MyFsm transitionC() { return D; }
        }, 
        D() {
           public MyFsm transitionA() { return A; }
        };

       public MyFsm transitionA() { return null; }
       public MyFsm transitionB() { return null; }
       public MyFsm transitionC() { return null; }
    }

In this example, we have four states: A, B, C and D.  State A defines transitionA().  State B defines transtitions transitionA() and transitonB().  States C and D define the transitions transitionC() and transitionA() respectively.

### Transition

#### Simple Transition

![Simple Transition](http://smc.sourceforge.net/Images/SimpleTrans.png)

A simple transition is a method that returns the next state of the FSM.  In its simplest form:
    
    Idle() {
        public MyFsm run() { return Running }
    

In this example, the next state of the FSM when this _transitionA()_ transition is fired is the **B** state.

#### An External Loopback Transition

![An External Loopback Transition](http://smc.sourceforge.net/Images/Loopback.png)

An external loopback leaves the current state of the FSM the same and "loops" back to it. This means that the state's exit and entry actions are executed. This is in contrast to an internal loopback transition.  For example:

    Idle() {
        public MyFsm timeout() { return Idle }
    }

#### An Internal Loopback Transition

![An Internal Loopback Transition](http://smc.sourceforge.net/Images/InternalLoopback.png)

Returning _null_ as the next state causes the Fsm to remain in the current state. This means that the state's exit and entry actions are not executed. This is in contrast to an external loopback transition.  For example:

    Idle() {
        public MyFsm timeout() { return null }
    }

#### A Transition with Actions

![A Transition with Actions](http://smc.sourceforge.net/Images/TransAct.png)

As transitions are methods, any arbitrary code can be executed in them.  For example: 

    Idle() {
        public MyFsm run() {
            Fsm.thisContext().stopTimer("Idle");
            Fsm.thisContext().doWork();
            return Running;
        }
    }

#### Transition Guards

![Transition Guards](http://smc.sourceforge.net/Images/TransGuard.png)

Transition guards are simple the code used to implement the decision about how to transition to the next state.  For example:

    Idle() {
        public MyFsm run() {
            MyContext ctxt = Fsm.thisContext();
            // Guard condition
            if (ctxt.isValid()) {
                // Actions
                ctxt.stopTimer("Idle");
                ctxt.doWork();
                // Next State
                return Running
            }
            ctxt.rejectRequest();
            return null; // loopback transition
        }
    }

### Entry and Exit Actions

![Entry and Exit Actions](http://smc.sourceforge.net/Images/EntryExit.png)

When a transition leaves a state, it executes the state's exit actions after executing the transition actions. When a transition enters a state, it executes the state's entry actions. A transition executes actions in this order:

1. "From" state's exit actions.
2. Set the current state to null.
3. The transition actions in the same order as defined in the .sm file.
4. Set the current state to the "to" state.
1. "To" state's entry actions.