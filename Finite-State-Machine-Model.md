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

### State Model

States are represented in Tron by Java enum singleton instances.  The enclosing enumeration class of these singletons forms a natural grouping of states, forming a nice analog to the [SMC state map](http://smc.sourceforge.net/SmcManual.htm).  The Java enumeration class implements the Fsm _Transitions_ interface:

    public enum State implements MyFsm {
        A, B, C, D;

       public MyFsm transitionA() { return null; }
       public MyFsm transitionB() { return null; }
       public MyFsm transitionC() { return null; }
    }

### Transition

#### Simple Transition

![Simple Transition](http://smc.sourceforge.net/Images/SimpleTrans.png)

A simple transition is a method that returns the next state of the FSM.  In its simplest form:

    public MyFsm transitionA() { return B }

In this example, the next state of the FSM when this _transitionA()_ transition is fired is the **B** state.

#### An External Loopback Transition

![An External Loopback Transition](http://smc.sourceforge.net/Images/Loopback.png)

An external loopback leaves the current state of the FSM the same and "loops" back to it. This means that the state's exit and entry actions are executed. This is in contrast to an internal loopback transition.  For example:

    A() {
        public MyFsm transitionA() { return A }
    }

#### An Internal Loopback Transition

![An Internal Loopback Transition](http://smc.sourceforge.net/Images/InternalLoopback.png)

Returning _null_ as the next state causes the Fsm to remain in the current state. This means that the state's exit and entry actions are not executed. This is in contrast to an external loopback transition.  For example:

    A() {
        public MyFsm transitionA() { return null }
    }

