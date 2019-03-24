## Some notes about token migration between Komodo notarized asset chains

### Extending import coin features for the migration of tokens
There already exists a framework for coin migration between asset chains.
The workflow of coin migration is like that:
* On the source asset chain user calls migrate_createburntransaction rpc and sends the burn transaction by sendrawtransaction call. This transaction burns some amount of coins by sending them to the OP_RETURN vout, making them unspendable and this amount will be restored in the destination chain providing the balance of burned and imported value.
* Notaries periodically calculate MoM value (merkle root of merkle roots) for several blocks and send a notary tx to the KMD chain. The merkle tree for the block with the burn tx also once gets into one of the such MoM fingerprints.
* Also, on the KMD chain notaries periodically calculate MoMoM (merkle root of MoM) value for a bunch of recent MoMs and send it along with MoMs back to asset chains.
* On the source chain the user runs the rpc migrate_createimportransaction and passes to it the created burn transaction. The call creates a new import tx and adds to it a proof of the burn tx existence. The proof contains the subset of merkle tree nodes, including the burn tx as a leaf, which is needed for future validation 
* On the main Komodo (KMD) chain the user calls migrate_completeimpottransaction with the created import tx. On this stage the proof object inside the import transaction is additionally extended with MoMs nodes. This would allow to caculate from this merkle tree subset the MoMoM value and by that way verify on the destination chain the burn transaction proof.
* The user sends this import to the destination chain where it is validated and added to a block.

That's okay for coins migration but for tokens it is more complicated.
A token tx is actually a coin tx with vouts with some amount and the token eval code plus an OP_RETURN vout with the token's id. 

A tokenid is actually a txid of the token base transaction which has some token parameters (like token name and issuer pubkey).
So a token constitutes token transactions with unspent vouts plus a token base tx.

Note: we now support migration of only non-fungible token transactions: such tokens always have non-divisible value equal to strictly 1 token. It is much simpler to burn and migrate such tokens.

For importing tokens we use the same feature that is used for coins: an import tx, which is a special transaction that is processed and validated in a special manner on daemon core level and for which the eval::Importcoin() validation function is called where we may add some consensus code for validating import txns.
An import tx also contains a burn tx in its opret and proof object with which on the destination chain we may check that the burn tx really exists on the source chain.

In case of token migration an import tx becomes actually a new token creation tx in the new chain (so we create a new token with a new tokenid but which is linked to the source token). Import tx has a usual token opreturn vout in its back with the name, description and originator pubkey which are exactly the same as in the source token base tx (from the source chain).
Import tx is also extended that its opret also contains an additional blob with the necessary data for validating the source migrated token (burn tx and proof object).

### Token migration issues
We may conclude that the migration of tokens is more complex than the migration of coins: we need not only to prove that token burn tx exists in the destination chain but also prove that it refers to the real token base tx and verify the token base parameters.

So there are some additional token migration issues and how they are solved:

* for imported token we want to ensure that it links to the source token. For this tokeninfo rpc outputs the burn tx  tokenid and source chain name. So a user may check that this is an imported token and that it is linked to the burn token tx. 
Also, the tombstone feature ensures that there could be only one burn transaction in the destination chain that burns  this source token token and together with that we burn only non-fungible non-divisible token provides one-to-one relation between the source and imported token.

* for imported token we want to ensure that its token name, description and originator pubkey really match to the source token corresponding params. This is needed because a token user/buyer should trust these parameters in the imported token too. For this, we put the source token creation tx marshalled into the import tx opreturn data and validate (compare) those parameters in the import tx and the source tx. We also check that the burn tx tokenid matches the hash of the source token base tx and this would mean that this token base tx is really the token creation tx for the burn tx.

* There stil remains a problem that we have no proof yet that the source token creation tx does really exist in the source chain (the notaries currently do not know about tokens and their specifics).
Such a tx could be mined in some other chain and a burn tx could be faked making it not as a token tx but just a normal tx with the opret imitating a correct token opret. To prevent such faking we need to validate (on the destination chain) that the burn tx is really a token transaction, that is it has both token inputs and outputs. For this TokenExactAmounts is called for burn tx which ensures that token input value >= token output value. This would mean that the burn tx is really a token transaction and passed token validation on the source chain (that is, has the correct token opret with the right tokenid).

* There might be another issue if we discovered that an import tx is a token and do not pay attention to normal vouts in it. The user could try to cheat the system adding some normal vouts that were not burned. So we should check normal vouts amount to burned amount for token imports too.

These extra measures (together with the validation features for importing coins) allow to ensure the validity of migrated tokens. 





