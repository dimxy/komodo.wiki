Various issues I got into while developing my first cc contract
### Test chain mining issue
On a test chain consisting of two nodes do not mine on both nodes - the chain might get out of sync. It is recommended to have only one miner node for two-node test chains.

### Try not to do more than one AddNormalInputs call in one tx creation code
FillSell function calls AddNormalInputs two times at once: at the first time it adds txfee, at the second time it adds some coins to pay for tokens. I had only 2 uxtos in my wallet: for 10,000 and 9 ,0000,000 sat. Seems my large uxto has been added during the first call and I receive 'filltx not enough utxos' message after the second call. I think it is always better to combine these calls into a single call.

### Nodes in your test chain are not syncing
You deployed a new or updated developed cc contract in Komodo daemon and see a node could not sync with other nodes in your network (komodo-cli ac_name=YOURCHAIN getpeerinfo shows synced blocks less than synced heaeds). It might be seen errors in console log. Most commonly it is the cc contract validation code problem. Your might have changed the validation rules and old transactions might become invalid. It is easy to get into this if you try to resync a node from scratch. In this case old transactions should undergo the validation. Use validation code logging and gdb debug to investigate which is the failing rule. If you really do not want to validate old transactions you might set up the chain height at which a rule begin to action with the code like this: if (strcmp(ASSETCHAINS_SYMBOL, "YOURCHAIN") == 0 && chainActive.Height() <= 501) return true;

to be continued...