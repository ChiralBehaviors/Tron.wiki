Describing the Finite State Machine model and how it is implemented in the framework

***

## FSM Example

The best way to understand the Tron FSM framework is to use a simple FSM example that we'll use to understand the framework.  We'll be using the same Task FSM from the SMC example.  Here's the state diagram:





## State Model

In Tron, the states of the finite state machine are represented by Java enumerations.  The use of enumerations has several advantages.  First, the instances of an enumerations are singletons.  This means that the states of the FSM are singletons.  This leads to a very efficient model because we don't have to cons up a bunch of instances to represent the same state.  Because these instances are public and statically accessible, you can use them in == comparisons.  Quite handy.

Java enumerations can also implement interfaces.  This is necessary as we'll see later, as the states of the FSM implement the transition interface of the FSM.  We can thus add methods to the enumeration class.  A little known feature of Java enumerations is that the enumeration instances, themselves, can override and implement methods, specializing their behavior.

So, what we end up with is an FSM state model where we program the 