# My notes and hints as a Notary Node operator

Here is my notes and hints how to diagnose and fix issues with running iguana and providing necessary environment for it, collected while being a NN operator.

### Error 'couldnt create duplicates tx' in iguana
NN operator's wallet should have several (20+) unspent P2PK utxos of 10,000 sat (or 100,000 for some coins) to create notarisations. To maintain those utxos user usually periodically calls iguana `splitfunds` rpc which sometimes may fail with 'couldnt create duplicates tx', so you eventually may run out of utxos needed for dPoW<br>
I found out several possible reasons why such an error may begin to appear (although `splitfunds` may have worked well until a certain moment). See them below.<br>

**Your notary address amount is too low.** Most probably you just do not have sufficient funds on your NN address. If this is the case you need just top up your address. (The address may run out of coins because it transacted too often and spend coins on miner fees.)<br> 
However, sometimes it may look that you have sufficient amount in the whole wallet but splitfunds returns the above error. I collected several cases that may lead to this issue:<br>

Sample: min amount for KMD for 20 utxos is 20 * 10,000 + 10,000 txfee = 0,0021 KMD

**Funds migrated to other addresses.** The 'insufficient funds' problem may be also due to funds migrated to other addresses in the wallet. I have not found yet why this may happen but I noticed that for coins KMD, AYA, MIL, EMC2 the primary NN address had too low amount and new addresses appeared in the wallet which had the most of my amount. By the way, I believe I have not done any funds movement for coins like MIL and AYA and EMC2 myself and I think maybe iguana sometimes uses `sendtoaddress` rpc or some other rpc to move funds what causes the 'change' to go to a new address (**TODO** to myself: investigate why new addresses appear in the wallet).<br>
How to fix: periodically send all funds to the NN address.<br>

**Funds are on coinbase P2PK output.** The insufficient funds issue may be also due to most of your funds being on the coinbase P2PK address. Iguana `splitfunds` rpc does not use P2PK outputs to create 10000 sat utxos for notarisation (as it may think of them as P2PK utxos already created for notarisations?). Check with `listunspent` rpc - maybe you have most of the funds on P2PK address.<br> 
How to fix: use `sendtoaddress` rpc to send all funds to P2PKH NN address, then use `splitfunds` rpc.<br>

**Empty listunspent.** Another case with the insufficient funds issue happened in coins like AYA and EMC2. When the 'couldnt create duplicates tx' error appeared in those coins I again noticed several new addresses in the wallet. Nevertheless I managed to use `sendtoaddress` to send all funds to the actual NN address. After that to recover listunspent results on AYA I used its `rescanblockchain` rpc.<br>
**NOTE:** listunspent rpc by default returns only transactions in blocks (so skips txns in mempool. Use `listunspent 0` to check txns also in mempool). Apparently iguana splitfunds rpc also uses only confirmed transactions. So you need to check if you have 1000 utxos in mempool and wait until they are mined.

**You recently sent some of your funds to other addresses and P2PKH output became empty.** If you sent coins to other addresses your P2PKH account (used for notarisations) may be drained first, so you may have plenty of coins in your wallet but all on the coinbase P2PK output. Transfer some coins to P2PKH address for notarisation to work again.   
**NOTE:** `listunspent` rpc may temporarily show an empty list or may not show some unspent outputs if some transactions are not yet confirmed. So wait until all txns are confirmed or use listunspent with minconf param set to -1 to show unconfirmed too.<br>
**NOTE** Until this [PR](https://github.com/KomodoPlatform/komodo/pull/638), for notary nodes, the transaction change (for e.g. when `sendtoaddress` rpc is called) was always sent to the P2PK output with the notary pubkey. This PR fixes this case by creating change outputs as P2PKH, reducing possibility of draining utxo for splitting.

**Chain is not progressing.**<br>
For MIL I also had the `splitfunds` error and I noticed that `listunspent` also showed an empty list. It turned out this chain had not been progressed in months. Apparently I forgot about a notification that it had gone to hibernation.

**Corrupt wallet.dat**<br>
Check for wallet errors, check if balance for your address is valid (matches to kmdexplorer)

**Wallet.dat may miss non-whitelisted transactions**<br>
There is a "-whitelistaddress" param (see komodo.conf or chain params). If this param is set then transactions from non-whitelisted addresses may not be added to your wallet. (This may affect your wallet balance if you topped up your wallet from other addresses). 
Check for 'is NOT passed wallet filter' log messages in debug.log.

**Other possible issues.** To diagnose more you may restart iguana with stdout and stderr output streams redirected into files like iguana.log and error.log for convenience (`iguana ... 1>iguana.log 2>error.log`). Additionally you may enable extra printf in the iguana C code (for this splitfunds error printfs of interest are in iguana_utxoduplicates() iguana_calcrawtx() iguana_signrawtx() functions) and rebuild it.
If to look into iguana logs, the 'insufficient funds' issue may expose itself as log messages like these:
* There is 'error signing raw <coin> utxoduplicates' log message.<br> 
* The created tx may have no vins (to see this you may enable a printf() to print vins in iguana_calcrawtx()).<br>
* Also the log printf("avail %.8f satoshis %.8f, txfee %.8f burnamount %.8f vin0.scriptlen %d num.%d",...) may show less 'avail' value than needed 'satoshi + txfee' (f.e. if you have most of amount on P2PK)

### How to find pubkey for address in aryacoin 
Normally we use `validateaddress address` for that but for AYA this command does not show pubkey. They have `getaddressinfo address` instead.
 

### Added extra printing to komodod getNotarisationsForBlock rpc
Now printing txhash, MoMoM, MoMoMDepth, ccId.
Sample output:
```
komodo-cli getNotarisationsForBlock 2999993    
KMD is a STAKED chain in era 2  // I guess this is incorrect output
{
  "KMD": [
    {
      "txid": "f0c31b9a8a8dbc167bcfe60b6b57cc0471c9805e4ca5d1bb7e65c215f891adaf",
      "chain": "KMD",
      "height": 2999980,
      "blockhash": "0b914c8f977dcc55c8653391a42d2147e4bb114272cd470181c64eeae95ba96f",
      "txhash": "9f45e4b706e327357622e53b4edfc7e0964d5f30e1e1debc777a961b00941740",  // This is notarisation tx from LTC
      "IsBackNotarisation": 2,
      "ccId": 0,
      "MoMoM": "0000000000000000000000000000000000000000000000000000000000000000",
      "MoMoMDepth": 0,
      "notaries": [
        11,
        12,
        19,
        20,
        39,
        47,
        49,
        50,
        51,
        57,
        58,
        59,
        60
      ]
    },
    {
      "txid": "a3b9737a9417c164af8542dfea5ea0ebb2540ea618e476498bb097f5ae4f2c76",
      "chain": "THC",
      "height": 1587728,
      "blockhash": "09bdb75901127a98fb178d2008751daaa16bc36f66efa00b5c5b0911cef5e290",
      "txhash": "0000000000000000000000000000000000000000000000000000000000000000",
      "IsBackNotarisation": 2,
      "ccId": 2,
      "MoMoM": "0000000000000000000000000000000000000000000000000000000000000000",
      "MoMoMDepth": 0,
      "notaries": [
        12,
        16,
        19,
        20,
        30,
        31,
        43,
        46,
        50,
        57,
        58,
        59,
        60
      ]
    },
    {
      "txid": "a27ccfd073fb701d46e3c72393c2cad8622eb5a8d61a7567fe4c12b39fe6b822",
      "chain": "JUMBLR",
      "height": 2177554,
      "blockhash": "0007897422ef9029275e287740f40b5299039bb608026b56c9e4e23c903c20d6",
      "txhash": "0000000000000000000000000000000000000000000000000000000000000000",
      "IsBackNotarisation": 2,
      "ccId": 0,
      "MoMoM": "0000000000000000000000000000000000000000000000000000000000000000",
      "MoMoMDepth": 0,
      "notaries": [
        2,
        3,
        6,
        12,
        18,
        32,
        43,
        46,
        47,
        50,
        57,
        58,
        59
      ]
    },
    {
      "txid": "10560c114a60bb96c92e212f381e662994fe60abe5278b804bade82b98bcb72d",
      "chain": "NINJA",
      "height": 954932,
      "blockhash": "025b5abf46a8eb9dd61ab2f8a6a6d5a87dcc65c001907a6706c65310614d3b58",
      "txhash": "0000000000000000000000000000000000000000000000000000000000000000",
      "IsBackNotarisation": 2,
      "ccId": 0,
      "MoMoM": "0000000000000000000000000000000000000000000000000000000000000000",
      "MoMoMDepth": 0,
      "notaries": [
        2,
        6,
        15,
        18,
        20,
        25,
        32,
        39,
        43,
        46,
        47,
        58,
        60
      ]
    }
  ],
  "LABS": [
  ]
}
```

The first notarisation for the 'KMD' chain is a back notarisation: we can see a "txhash": "9f45e4b706e327357622e53b4edfc7e0964d5f30e1e1debc777a961b00941740" - this is notarisation tx from LTC.

Other notarisations are direct for the THC, JUMBLR, NINJA asset chains.

Here is the opreturn from the LTC notarisation tx (for the KMD back nota):
```
litecoin-cli getrawtransaction 9f45e4b706e327357622e53b4edfc7e0964d5f30e1e1debc777a961b00941740 true
...
    {
      "value": 0.00000000,
      "n": 1,
      "scriptPubKey": {
        "asm": "OP_RETURN 6fa95be9ea4ec6810147cd724211bbe447212da4913365c855cc7d978f4c910bacc62d004b4d4400",
        "hex": "6a286fa95be9ea4ec6810147cd724211bbe447212da4913365c855cc7d978f4c910bacc62d004b4d4400",
        "type": "nulldata"
      }
    }
...
```
The opreturn 6a286fa95be9ea4ec6810147cd724211bbe447212da4913365c855cc7d978f4c910bacc62d004b4d4400 decoded as:
```
Coin: KMD
Notarised Block: 2999980
Notarised Blockhash: 0b914c8f977dcc55c8653391a42d2147e4bb114272cd470181c64eeae95ba96f // same blockhash that is in the notarisation tx in the KMD chain
```

Note that IsBackNotarisation == 2 does not mean anything. 2 is a default value that just requests calling DetectIsBackNotarisation function.
