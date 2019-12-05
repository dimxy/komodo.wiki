# Marmara Antara (CC) Module Validation Rules

This is a specification for rules enforced for Marmara cc transactions in Marmara module validation code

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
* check that the funcid matches issue/transfer tx kind ('B' -> 'I', 'R' -> 'T')
* check 'Request credit for self' rule: check that the pubkey in the opret matches the pubkey in the normal vins
* check baton presence

### 'Issue Credit' (funcid='I') and 'Transfer Credit' (funcid='T')
For 'Issue Credit' tx:
* Validate 'Create Loop' tx
For 'Transfer Credit' tx
* Validate 'Request Credit' tx
For both tx kinds check:
* validate the request tx is not in mempool
* check that cc opret is parseable
* check mature height in create tx is more than current height 
* check the pubkey in opret matches endorser/issuer pubkey in cc vout
* check new issuer/endorser activated amount equals amount in endorser/issuer cc vout
* check the baton spending
* disable spending the settlement marker
Only for 'Issue Credit' tx:
* check for the settlement marker presence
* check createtxid in opret matches previous txid
Only for 'Transfer Credit' tx:
* check locked-in-loop fund redistribution: 
    - 1/N loop amount is taken from the new endorser activated address and goes to 1of2 loop address
    - 1/N fund is returned to the previous endorsers normal addresses
* check createtxid in opret matches createtx in previous tx opret

## Rules for settlement tx normal settlement (funcid='S') or patial settlement (funcid='D'):
* check the the chain height > mature height
* check settlement marker spending
For 'S' and 'D': 
* check the all the available LCL amount goes to the credit receiver normal
For 'S':
* check the available amount equals loop amount in opret
For 'D':
* check the available amount less than loop amount in opret

NOTE: the baton remains unspent in the loop if a miner closes the loop!

## Rules for Marmara stake tx validation:
Stake tx is the last tx of a PoS block that spends staling utxo to self.<br>
Staking utxo is an activated utxo that participated in PoS algorithm
These rules are invoked by PoS code (not by the Marmara module validation code):
* check cc opret is present in cc vout
* check vout size = 1
* check stake tx opret matches staking utxo opret
There are other stake tx checks by the PoS algorithm

## Rules for Marmara coinbase tx validation:
These rules for checking Marmara coinbase are invoked by the consensus code (not by the Marmara module validation code):
* check cc opret is present in cc vout
* check marmara coinbase funcid 
There are other coinbase tx checks by the base consensus code
 


