# Some notes about token migration between Komodo notarized asset chains.

There already exists a method of coin migration between asset chains.
The workflow of coin migration is like that:
* On the source asset chain user calls migrate_createburntransaction rpc and sends the burn transaction by sendrawtransaction call
* Notaries periodically calculate MoM (merkle root of merkle roots) value for several blocks and send a notary tx to the KMD chain
* Also, notaries periodically calculate MoMoM (merkle root of MoM) value for a bunch of recent MoMs and send it along with MoMs back to asset chains
* On the source chain the user runs the rpc migrate_createimportransaction and passes to it the created burn transaction. The call creates a new import tx and adds to it a proof of the burn tx existence. The proof contains the subset of merkle tree nodes, including the burn tx as a leaf, which is needed for future validation 
* On the main Komodo (KMD) chain the user calls migrate_completeimpottransaction with the created import tx. On this stage the proof object inside the import transaction is additionally extended with MoMs nodes. This would allow to caculate from this merkle tree subset the MoMoM value and by that way verify on the destination chain the burn transaction proof.

