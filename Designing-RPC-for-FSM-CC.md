# RPCs for FSM CC module designing

## Initial requirements
'FSM' states for Finite State Machine.
It is supposed that the FSM module has FSM descriptions defined with fsmdefine rpc which serve as templates for FSM instances created with fsmcreate.
A FSM CC module has state enum and state transition map defined in the initial opreturn transaction.
State transition are driven by events.
FSM module should support internal and external events

## rpc descriptions
### fsmdefine
fsmdefine - define a finite state machine.
Parameters:
fsmdefine name 'json-description'
returns a fsm definition transaction, its txid serves as fsmdefinitionid in call to fsmcreate

### fsmcreate
fsmcreate - create and run a fsm instance
Parameters
fsmcreate fsmdefinitionid
