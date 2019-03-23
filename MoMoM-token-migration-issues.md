### Some notes about token migration between Komodo notarized asset chains.

There already exists a method of coin migration between asset chains.
The workflow of coin migration is like that:
* On the source asset chain user calls migrate_createburntransaction rpc and sends the burn transaction by sendrawtransaction call. This burn transaction burn some amount of coins by sending them to the OP_RETURN vout, making them unspendable.
* Notaries periodically calculate MoM value (merkle root of merkle roots) for several blocks and send a notary tx to the KMD chain. The merkle tree for the block with the burn tx also once gets into one of the such MoM fingerprints.
* Also, on the KMD chain notaries periodically calculate MoMoM (merkle root of MoM) value for a bunch of recent MoMs and send it along with MoMs back to asset chains.
* On the source chain the user runs the rpc migrate_createimportransaction and passes to it the created burn transaction. The call creates a new import tx and adds to it a proof of the burn tx existence. The proof contains the subset of merkle tree nodes, including the burn tx as a leaf, which is needed for future validation 
* On the main Komodo (KMD) chain the user calls migrate_completeimpottransaction with the created import tx. On this stage the proof object inside the import transaction is additionally extended with MoMs nodes. This would allow to caculate from this merkle tree subset the MoMoM value and by that way verify on the destination chain the burn transaction proof.
* The user sends this import to the destination chain where it is validated and added to a block.

That's okay for coins migration but for tokens it is more complicated.
A token tx is actually a coin tx with vouts with some amount and the token eval code plus an OP_RETURN vout with the token's id. 

A tokenid is actually a txid of the token base transaction which has some token parameters (like token name and issuer pubkey).
So a token constitutes token transactions with unspent vouts plus a token base tx.

Note: we now support migration of only non-fungible token transactions: such tokens always have non-divisible value = 1 token. It is much simpler to burn and migrate such txns.

For importing tokens we use the same feature that is used for coins: an import tx which is processed and validated in a special way on daemon core level and for which the eval::Importcoin() validation function is called.
An import tx also contains a burn tx in its opret and proof object which may be used on the destination chain to check that the burn tx exists on the source chain.

From all that we may conclude that token import is more complex than coin import: we need not only to prove that token burn tx exists in the destination chain but also prove that it refers to the real token base tx and verify the token base parameters.

So there are following additional token migration issues and their solving:



