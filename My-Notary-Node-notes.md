# My notes and hint as a Notary Node operator

Here is my notes and hints collected while being a NN operator.

### Error 'couldnt create duplicates tx' in iguana
NN operator's wallet should have several unspent utxos of 10,000 sat (or 100,000 for some coins). For this he usually calls iguana 'splitfunds' rpc which may fail with 'couldnt create duplicates tx', so you eventually will run out of utxos for dPoW<br>
I collected several possible reasons why it may begin to fail (although initially it may have worked well).<br>
Most probably you do not have sufficient funds on your NN address.<br>
The insufficient funds problem may be due to funds migrating to other addresses in the wallet. I have not found yet why this may happen but for some my coins KMD, AYA, MIL the main address had too low amount and new addresses appeared in the wallet which had coins. I do not do any funds movement for MIL and AYA, maybe iguana uses sendfunds which causes the change to go to new address (TODO check this).
How to fix: periodically send all funds to the NN address.<br>
The insufficient funds issue may be also due to all fund being on the coinbase P2PK address. Check with listunspent if you have most of the funds on P2PK address. How to fix: use sendtoaddress to send all funds to P2PKH NN address than use splitfunds rpc.<br>
Another case with the insufficient funds issue happened in coins like AYA, MIL and EINSTEINEUM. When the 'couldnt create duplicates tx' appeared in those coins I again noticed several new addresses in the wallet. But I also noticed that for MIL listunspent showed a empty list at the same time. Nevertheless I managed to use sendtoaddress 

To diagnose more you may restart iguana with redirected stdout and stderr into files like iguana.log and error.log to have more info in files. Additionally you may enable various printf in the iguana code (for this specific error printfs of interest are in iguana_utxoduplicates() iguana_calcrawtx() iguana_signrawtx()) and rebuild it.
If look into iguana logs, the 'insufficient funds' issue may expose as several log messages:
'error signing raw <coin> utxoduplicates' log message. 
The created tx may have no vins (you may enable a printf to print vins in iguana_calcrawtx()).
Also the log "avail %.8f satoshis %.8f, txfee %.8f burnamount %.8f vin0.scriptlen %d num.%d" may show less 'avail' value than needed 'satoshi + txfee' 

### How to find pubkey for address in aryacoin 
Normally we use `validateaddress address` for that but for AYA this command does not show pubkey. They have `getaddressinfo address` instead.
 
