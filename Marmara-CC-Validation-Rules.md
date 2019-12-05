# Marmara Antara (CC) Module Validation Rules

This is a specification for cc transaction rules checked in Marmara module validation code

## Rules common for all kinds of the Marmara txns
### ensure no coins are moved away to other cc modules or normal outputs or injected from normal inputs or other cc modules except initial activation funding or settlement:
* check sum of marmara cc inputs equals to sum of marmara cc outputs.<br>
Exceptions are:
    - coins to normal outputs are allowed only for settlement tx (funcid='S' or 'D')
    - coins from normal inputs are allowed only for coins activation (funcid='A').<br>
Coin activation txns are funded from normal inputs, so we could only validate them when such txns are being spent. If such txns are considered as invalid we cannot remove them from the chain and should simply ignore them. To correctly calculate the amount of activated coin (ignoring possible invalid 'A' tx outputs) we will use both in the validation and in rpc code a unified function IsMarmaraVout() that will be checking vin txns.
* coins from normal inputs are allowed only to the same cc vout pubkey (that is, Marmara coin activation is only to self)

### Rules for creating activated coins (funcid='A')
See common rules for funcid='A'

## Rules for stake txns validation:
Stake tx outputs participate in PoS algorithm. If a stake tx vout vins it is spent to self in the last tx of a PoS block.<br>
These rules are invoked by staking code (not by the Marmara module validation code)
...

 


