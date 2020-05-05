# The description of kogs cc module validation rules

Kogs cc operates with NFTs representing kogs, slammers, containers and packs.
There are also non-NFT but similar objects like gameconfigs, players, games and batons.
All NFTs and non-NFT objects contain EVAL_KOGS evalcode so they are sent over the kogs cc validation code.

NFT transfers with no kogs cc OP_RETURN vout are not validated and considered as kogs or slammers free transfers between users, the only exception is that such transfers are disabled with the kogs global pubkey (to prevent unauthorised transfers from game and container 1of2 addresses). 

Other kogs transactions contain OP_RETURN vout with funcid and objectType fields. There are only two funcids possible: creation 'c' and transfer 't'. The objectType field determines the object structure type.  
Some kogs transaction objectTypes  are operation codes and validated by kogs cc validation function.
Those operations are: adding and removing kogs to/from container, depositing and claiming containers to/from game, slam data creation, baton or gamefinished object creation and stopping player advertising.
Other funcids are prohibited in the validation code (however they are still possible in object creation transactions that are not sent through the cc validation code as they do not contain cc inputs. Such creation transactions are validated when they are being spent by txns with operation codes. The descriptions of that are following below).

### Validation rules for baton and gamefinished creation 
Batons indicate slam turn passing to next player, they also contain the next state of the kogs stack and the won kogs by the players. The Gamefinished object is the final baton for a game and it also contains the won kogs by the players and yet the winner playerid.
Batons or gamefinished spend the previous initial game or slam data tx.   
Gamefinished tx also contains token vouts to return the deposited containers to the owners.

The performed checks are:
* Load the previous initial game or slam data object, the loading function checks the the previous object is valid
* Load the previous game object and check the fixed baton amount value (TODO: combine with the previous check).
* Call baton creation function to create a test baton or gamefinished object and compare it with the validated object

Only for gamefinished:
* check that all tx 1of2 vin addresses match the gameid  
* check that all container vouts are sent to the container's owner by checking the destination pubkeys  

Only for baton:
* check no spendings with global pubkey (no spending from 1of2 is allowed for batons)

### 