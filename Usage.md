This page describes the construction and use of a Tron Finite State Machine
***

## Construction

The construction of an Fsm is done via a static factory method on the Fsm class: 

     /**
     * Construct a new instance of a finite state machine.
     * 
     * @param fsmContext
     *            - the object used as the action context for this FSM
     * @param transitions
     *            - the interface class used to define the transitions for this
     *            FSM
     * @param initialState
     *            - the initial state of the FSM
     * @param sync
     *            - true if this FSM is to synchronize state transitions. This
     *            is required for multi-threaded use of the FSM
     * @return the Fsm instance
     */
    public static <Context, Transitions> Fsm<Context, Transitions> construct(Context fsmContext,
                                                                             Class<Transitions> transitions,
                                                                             Enum<?> initialState,
                                                                             boolean sync)

For example:

    MyContext context = ....
    Fsm<MyContext, MyFsm> fsm = Fsm.construct(context, MyFsm.class, Protocol.Initial, true);

In this example, the fsm is constructed using the context instance, MyFsm as the transitions interface definition, using the Protocol.Initial as the initial state of the FSM, and will synchronize state transitions of the FSM.

## FSM API

