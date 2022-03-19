### Description of a MustPayCC Generic Eval Draft Version

MustPayCC generic eval allows to lock coins or token and spend them only if a spending transaction has a cc vout satisfying a condition in the MustPayCC parameter and also has the required amount.<br>
MustPayCC allows to spend a cc vin by using the whole condition or a subset of conditions in the MustPayCC parameter.<br>

How MustPayCC works:<br>
when a vin with MustPayCC eval code is spent the validation code looks for a vout in the spending transaction which has a cryptocondition that matches the condition store in the MustPayCC eval parameter.<br>
The condition in MustPayCC param is anonymised to preserve space. When matching is performed the MustPayCC validation code is trying to compare the whole output condition or its subcondition with the checked MustPayCC param condition. To compare with the MustPayCC checked condition conditions or subconditions in tx outputs are also anonymised.<br>

There are couple of rpcs to help to create MustPayCC parameters and transactions with cryptoconditions including evals:<br>
`komodo-cli -ac_name=MYCHAIN makemustpayccparam amount 'cc-json'` - requires amount and condition in json, both are put into MustPayCC parameter (the condition in the anonymous format)

`komodo-cli -ac_name=MYCHAIN createccevaltx 'tx-json'` - allows to create and sign a transaction with cc vins and vouts. The rpc also will add necessary normal vins itself if total inputs is less than outputs.
tx-json param:<br>
'{ "vins": [...], "vouts": [...], "vinccs": [...] }'
* 'vins' - vin array in the format: '"vins":[{"hash": prev-tx-hash, "n": prev-utxo-n }, {...}]'<br>
* 'vouts' - vout array in the format: '"vouts":[{"nValue": satoshis, "Destination": address-or-pubkey, "cc": condition-in-json }, {...}]'<br>
* 'vinccs' - array of cc used for spending cc utxos, the format is: '"vinccs": [{ "cc": condition-in-json, "sign": true/false }, {..}]'<br>

Why do we need the 'vinccs' array of condition? it is used to indicate which cc vins we want to sign with the pubkey in -pubkey komodod param and which should not be signed at all (that is, which are locked on a generic eval cc utxo): note property "sign" which can be true or false.<br>

### Example of MustPayCC use
This example is to demonstrate how to lock tokens on MustPayCC eval and spend them only if the tx has a vout with a specific pubkey  
To find a token utxo to spend use tokenv2indexkey to get a cc index key for a pubkey and then getaddressutxos to get token utxos:
```
./komodo-cli -ac_name=EASSETS02 tokenv2indexkey 035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db
[
  "Cf56DKdAJt3TC46J9RDCP1eVFRsmwHz6uz",
  "CVaspsYruDTo4juqg3tSBzRLfyiTpA7uqP",
  "CKkbS8tnrJe8Ci3wY3DkDtY6bXm87kjXZW"
]
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 getaddressutxos '{"addresses":["CVaspsYruDTo4juqg3tSBzRLfyiTpA7uqP"]}'  1
[
  {
    "address": "CVaspsYruDTo4juqg3tSBzRLfyiTpA7uqP",
    "txid": "f17052a7548287f91c86f7ad48131f0cb6ba17f9d341a9a9628dfed7f0e66823",
    "outputIndex": 1,
    "script": "4c5e4ea25ba02ea003800102af278001f58122740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79a129a5278020c440145cd59b832e38e39ed5903a8a2f4d94b4059735a160d12b06219019cea58103020000cc",
    "satoshis": 8,
    "height": 45
  }
]
```
We found one token utxo.<br> 
Now we need to create MustPayCC parameter. Use makemustpayccparam:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 makemustpayccparam 1 '{"type":"threshold-sha-256","threshold":1,"subfulfillments":[{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"}]}'
010000000000000001010201012da22b80207dfebaac73f82b11b3ea72b0f612caa50eefd407c49e2fcc10822820cb91f91e810302040082020204
```
We created a MustPayCC parameter with a condition (anonymised) which requires that there must be an output with a secp256k1 condition with some publicKey. The param also has an amount of 1 satoshi which must be the value of the destination utxo which MustPayCC would try to locate. We will use this parameter in creation of a tx to lock token on the eval. 

Now create a cc tx to send tokens to MustPayCC eval (0x86), note the data we got on the previous step is passed in the param of the eval condition with codehex 0x86 (MustPayCC code):
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 createccevaltx '{"vins":[{"hash":"f17052a7548287f91c86f7ad48131f0cb6ba17f9d341a9a9628dfed7f0e66823","n":1}],"vouts":[{"nValue":1,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"86","param":"010000000000000001010201012da22b80207dfebaac73f82b11b3ea72b0f612caa50eefd407c49e2fcc10822820cb91f91e810302040082020204"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]}},{"nValue":7,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]}}],"vinccs":[{"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]},"sign":true}]}'
...
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 sendrawtransaction ...
fa0ff3be77881ba96dbd478253297b4b805fa7c296f6eb286be0c1b1c9bb45b6
```
Note the txid of the sent transaction. Also the vout number with the MustPayCC eval is 0. This will be used for the next transaction which will spend this cc output.<br>
You could copy the json above into an online json formatter like https://jsonformatter.curiousconcept.com/ to see it formatted.<br>

Now create a tx to spend the above MustPayCC eval utxo:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 createccevaltx '{"vins":[{"hash":"fa0ff3be77881ba96dbd478253297b4b805fa7c296f6eb286be0c1b1c9bb45b6","n":0}],"vouts":[{"nValue":1,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"}]}}],"vinccs":[{"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"eval-sha-256","codehex":"86"}]},"sign":false}]}'
``` 
We just made a cc tx with an added token vout having a secp256k1 condition with the same pubkey which was used in the MustPayCC param secp256k1 condition. You could try to use another pubkey to see whether the tx fails.

