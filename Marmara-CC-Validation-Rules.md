# Marmara Antara (CC) Module Validation Rules

This is a specification for cc transaction rules checked in Marmara module validation code

## Rules common for all kinds of the Marmara txns
### Check transaction balance
Ensure no coins are moved away to other cc modules or normal outputs or injected from normal inputs or other cc modules except initial activation funding or settlement:
--- check sum of marmara cc inputs equals to sum of marmara cc outputs.<br> 
Exceptions are:
    - coins to normal outputs are allowed only for settlement tx (funcid='S' or 'D')
    - coins from normal inputs are allowed only for coins activation (funcid='A'), create loop ('B") and request credit ('R') transactions.<br>
These kinds of tx are funded from normal inputs, so we could only validate them when such txns are being spent. If such txns are considered as invalid we cannot remove them from the chain and should always ignore them. To correctly calculate the amount of activated coin (ignoring possible invalid 'A' tx outputs) we will use both in the validation and rpc code a unified function IsMarmaraVout() that will be checking such txns and selecting only valid txns.
* coins from normal inputs are allowed only to the same cc vout pubkey (that is, Marmara coin activation is always only to self)
### Opreturns are valid
* ensure each tx' cc vout has a parseable cc opret 

## Rules for tx creating activated coins (funcid='A')
See common rules for funcid='A'

## Rules for lock in loop coins:
### Two kinds of request txns: 'Create Loop' tx (funcid='B') and 'Request Credit' tx funcid='R'
These tx are funded from normal coins so they will be checked when they are being spent by Issue or Transfer txns.
The checks for validity of the txn of these kinds are:
* check that the funcid matches issue/transfer tx
* Check 'Request credit for self' rule: check that the pubkey in the opret matches the pubkey in the normal vins
* check baton presence

### 'Issue Credit' (funcid='I') and 'Transfer Credit' (funcid='T')
For 'Issue Credit' tx:
* Validate 'Create Loop' tx
For 'Transfer Credit' tx
* Validate 'Request Credit' tx
For both tx kinds check:
* Validate the request tx is not in mempool
* Check that cc opret is parseable
* Mature height more than current height 
* check the baton spending
* disable spending the settlement marker
Only for 'Issue Credit' tx:
* check for the settlement marker presence
Only for 'Transfer Credit' tx:
* check locked-in-loop fund redistribution: N-1/N fund is returned to the previous endorsers


## Rules for settlement tx (funcid='S' or 'D'):
check chain height > mature height


## Rules for stake txns validation:
Stake tx outputs participate in PoS algorithm. If a stake tx vout vins it is spent to self in the last tx of a PoS block.<br>
These rules are invoked by staking code (not by the Marmara module validation code)
...

 


