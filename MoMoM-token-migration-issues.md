## Some notes about token migration between Komodo notarized asset chains

### Extending import coin features for the migration of tokens
There already exists a framework for coin migration between asset chains.
The workflow of coin migration is like that:
* On the source asset chain user calls `migrate_createburntransaction` rpc and sends the burn transaction by sendrawtransaction call. This transaction burns some amount of coins by sending them to the OP_RETURN vout, making them unspendable and this amount will be restored in the destination chain providing the balance of burned and imported value.
* Notaries periodically calculate MoM value (merkle root of merkle roots) for several blocks and send a notary tx to the KMD chain. The merkle tree for the block with the burn tx also once gets into one of the such MoM fingerprints.
* Also, on the KMD chain notaries periodically calculate MoMoM (merkle root of MoM) value for a bunch of recent MoMs and send it along with MoMs back to asset chains.
* On the source chain the user runs the rpc migrate_createimportransaction and passes to it the created burn transaction. The call creates a new import tx and adds to it a proof of the burn tx existence. The proof contains the subset of merkle tree nodes, including the burn tx as a leaf, which is needed for future validation 
* On the main Komodo (KMD) chain the user calls `migrate_completeimpottransaction` with the created import tx in hex as a parameter. On this stage the proof object inside the import transaction is additionally extended with MoMs values. This will allow to calculate the MoMoM value from this merkle tree subset and by that verify the burn transaction proof on the destination chain.
* Finally the user sends this import transaction to the destination chain where it will be validated and added to a block.

That's okay for coins migration but for tokens this is more complicated.
A token tx is actually a coin tx with cryptocondition vouts with some amount and the token eval code in them plus a specially formatted OP_RETURN vout where the token's id is stored. 

A tokenid is actually a txid of the token base transaction which has some token parameters (like token name and issuer pubkey).

So a token constitutes token transactions with unspent vouts plus a token base tx.

Note: we now support token migration for only non-fungible token: such tokens always have non-divisible value equal to strictly 1 token. It is much simpler to burn and migrate such tokens.

For importing tokens we use the same features that is used for coins: an import tx, which is a special transaction that is processed and validated in a special manner on daemon core level and for which the eval::Importcoin() validation function is called where we can add some consensus code for validating imported tokens.
An import tx also contains a burn tx in its opret and proof object with which on the destination chain we may check that the burn tx really exists on the source chain.

In case of token migration an import tx becomes actually a new token creation transaction ('tokenbase') in the destination chain (actually in the destination we create a new token with a new tokenid but this token is linked to the source token). Import tx has a usual token opreturn vout with the name, description and originator pubkey which are exactly the same as in the source token base tx (from the source chain).
Also import tx is extended that its opret contains an additional 'import data' blob with the necessary data for validating the link to the source token (burn tx and proof object).

### Token migration issues
Obviously the migration of tokens is more complex than the migration of coins: we need not only to prove that the burn tx exists in the source chain but also prove that it refers to the real tokenbase transaction and verify the token base parameters.

So there are some additional token migration issues and how they are solved:

* for imported token we want to ensure that it links to the source token. 

For this `tokeninfo` rpc now outputs the burn tx  tokenid and source chain name. So a user would know that this is an imported token and that it is linked to some token in the source chain. 

The tombstone feature ensures that there may be only one burn transaction in the destination chain that burns this source token, and if we allow to burn only non-fungible non-divisible token it provides one-to-one relation between the source and imported token.

* for imported token we want to ensure that its token name, description and originator pubkey really match to the source token corresponding params. This is needed because a token user/buyer should trust these parameters in the imported token too. For this, we put the source token creation tx marshalled into the import tx opreturn data and validate (compare) those parameters in the import tx and the source tx. We also check that the burn tx tokenid matches the hash of the source token base tx and this would mean that this token base tx is really the token creation tx for the burn tx.

* There stil remains a problem that we have no proof yet that the source token creation tx does really exist in the source chain (the notaries currently do not know about tokens and their specifics).

Such a tx could be mined in some other chain and a burn tx could be faked making it not as a token tx but just a normal tx with the opret imitating a correct token opret. 

To prevent such fakes we need to validate that the burn tx is really a token transaction, that is it has both token inputs and outputs. For this the rpc method `migrate_createburntransactionsource` now calls TokenExactAmounts for burn txid which ensures that token cc input value == token cc output value and verify that tokenbase tx exists in the source chain. This ensures that the passed burn tx is really a token, has a correct token opret and refers to real token transactions and tokenbase.

The rpc `migrate_createburntransactionsource` can verify not only token burn transactions but coin too. So notaries should call 

* There might be another issue if we discovered that an import tx is a token and do not pay attention to normal vouts in it. The user could try to cheat the system adding some normal vouts that were not burned. 

So we should also check that import tx normal vout total amount matches to burned normal amount.


***

These extra measures (together with the basic validation features for importing coins) allow to ensure the validity of migrated tokens. 





