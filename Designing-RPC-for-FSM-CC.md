# RPCs for FSM CC module designing

## Initial requirements
'FSM' states for Finite State Machine.  
It is supposed that the FSM module has FSM descriptions defined with fsmdefine rpc which serve as templates for FSM instances created with fsmcreate.  
A FSM CC module has state enum and state transition map defined in the opreturn of the initial transaction.  
State transition are driven by events. FSM module should support internal and external events

## RPC descriptions
### fsmdefine
fsmdefine - define a finite state machine.  
Parameters:
fsmdefine name 'fsm-json-definition'  
returns a fsm definition transaction which txid serves as fsmdefinitionid in call to fsmcreate

### fsmcreate
fsmcreate - create and run a fsm instance  
Parameters:
fsmcreate fsmdefinitionid 
returns fsminstance creation transaction which txid is a fsminstanceid 

### fsmcreatetransition
fsmcreatetransition - create a state transition transaction (for a dapp evaluating the FSM instance)  
Parameters:
fsmcreatetransition fsminstanceid

### fsminstanceinfo
fsminstanceinfo - returns info about fsminstance (current state).  
Parameters:
fsminstanceinfo fsminstanceid

### fsm-json-definition

