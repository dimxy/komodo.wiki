

### Errors 'tx inputs not found' on komodod start:
tx inputs not found tx=982ca8a3fea28d2c19f145ff7796450df4ffabb6faa95ab2d29d6dd9ec7f14a4 prev=a8e6f4673a760c558bec610c68ebde4368fc21a579ca221ec4a92548a24c1607
ERROR: AcceptToMemoryPool: tx inputs not found
tx inputs not found tx=1681b0f9c04ad1850c09676131559ba5d6519ae4b5757c90decc3ed11e5eed8c prev=cbf952effe5335db952092976dcffba69d571ba44cc5561aeaee541bc4083810
ERROR: AcceptToMemoryPool: tx inputs not found
...
'prev' is the coinbase tx. The research showed that its block (which hash was not output in gettransactions rpc but it was present in the wtx object) was not in the chain. Seems I sent the tx like 982ca8a3fea28d2c19f145ff7796450df4ffabb6faa95ab2d29d6dd9ec7f14a4 and it was saved in the wallet. But later the chain was reorged and its block was disconnected.
On start komodod tried to add wallet txes and got that error.

### Error 'Coinbase pays too much' when node starts to resync (at height=1)
In my case it was because I added key chain params (namely ac_import=pubkey) not when chain first run but at some height
so magic value changed with adding new params, but the magic number is used in the first coinbase tx (h=1) to calc reward. So I temporary removed new param and restared the node from h=0 and resync was okay

### Error 'Failed merkle block->MoM' returned on migrate_creatimporttransaction when migrating coins
This error could be also returned from getassetchainproof rpc
The problems was that I did not update to the last version in April when notary elections were going on.
So my komodod had several outdated notary pubkeys, therefore it could not validate some incoming back notarisations and did not save them in database. As result when I try to obtain the proof for a txn (for which there was no the bn in db) the program searched till the next saved back notarisation which did not included mom for the txn's block and failed (actually merkle root calced changed because of incorrect nIndex passed into func getting merkle root for the MoM branch, the nIndex calced from the txn's block till bn's height, it was bigger that bn's MoMdepth. And that was a unexpected side way to find out that the txn's block was not in bn's MoM)
