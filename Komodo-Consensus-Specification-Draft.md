## My Draft Inventory for Komodo Consensus Rules and Non-consensus P2P Message Checks

The purpose of this doc is to list all Komodo chain consensus rules to refer to them in code and docs, f.e. to help to find out missed or unimplemented rules in new rust-based zebra (Kebra) codebase.

## KMD Main Network Rules
### KMD Network PoW Block-level Rules
The rules in this section are for PoW KMD Main network (excluding rules for PoS and asset chain) 

#### KMD0001 Target is valid
```
if ASSETCHAINS_ALGO is ASSETCHAINS_EQUIHASH or height <= 1 then  
  Limit is set to params.powLimit
else  
  Limit is set to params.powAlternate
```
If Target is negative or zero or target is over limit the block is invalid.
Note: using ASSETCHAINS_ALGO for KMD mainnet probably was not intended but anyway this parameter should not be changed in the komodo.config or cmd line.

#### KMD0002 Block Hash is below Target
if block hash is over the Target the block is invalid. 
Target is calculated according to zcash rules.
This rule is activated after block 792000

#### KMD0003 Check Equihash Solution

#### KMD0004 For height 0 PoW is not checked

#### KMD0005 Fail known block with BLOCK_FAILED_MASK set
Fail already known block with BLOCK_FAILED_MASK set

#### KMD0006 Already known block is accepted

#### KMD0007 Block too far in future
If block time >= current time + 300 sec the block is invalid 

#### KMD0008 Block version too low
For height > 0 if block version less than 4 the block is invalid



### KMD Network Legacy Z-transaction Block-Level Rules

to be continued...

### KMD Network DPoW Block-Level Rules

to be continued...

### KMD Network PoS Block-Level Rules

to be continued...


### Non-consensus checks in P2P Message Processing

