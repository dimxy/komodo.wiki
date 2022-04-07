# MustPayCC and MustPayPKH Generic Evals Description and Sample Usage

## What's new
Updated for cc script extensions (see below)
More updated for cc script shared variables, python eval_assets.py demo script added, MustPayPKH eval added 

## Concept
MustPayCC and MustPayPKH generic evals allow to lock coins or token and spend them only if the spending transaction has a cc or normal vout satisfying the condition in the MustPay... eval parameter ('rule condition') and also has the amount denoted by the eval param script.<br>
Additionally, MustPayCC allows to spend a cc vin by using the whole or a subset of the rule condition in the MustPayCC eval parameter.<br>

How MustPayCC works:<br>
when a vin with MustPayCC eval code is being spent, its validation code looks in the spending transaction for a cc vout which has a cryptocondition that matches the rule condition stored in the MustPayCC eval parameter.<br>
When matching is performed the MustPayCC validation code is trying to compare the whole condition in the tx outputs or their subconditions with the rule condition in the MustPayCC eval param. To compare with the MustPayCC checked condition conditions or subconditions in tx outputs are also anonymised.<br>
MustPayPKH works almost in the same way apart from it searches for normal addresses in vouts, for cc vouts.


## CC scripting extension
A CC scripting extension has been added to the EASSETS01 chain.
A CC script is a btc-like script extended for use to calculate and check the value of cc tx output amounts. A cc script is intended to provide more advanced logic for generic evals like MustPayToCC or MustPayToPKH evals.<br>
A CC script is basically a BTC script which additionally allows to access several preloaded variables like 'cc vin amount' and user-defined variables (like token price or whatever) and make calculations with btc script math opcodes. The result of the cc script is always an amount value which is used by the MustPayCC eval to validate the destination output amount.<br>
OP_MUL and OP_DIV opcodes are additionally enabled for cc scripts.<br>
There are two kinds of cc scripts used: 'LoadScript' and 'AmountScript': A LoadScript preloads some user-defined or pre-defined variables into interpreter memory to make them accessible in a AmountScript. To create both scripts use makeccscript rpc.<br>
<br>

## Helpers RPCs
There are several of rpcs to help to create MustPay.. generic eval parameters and transactions with cryptoconditions with those generic evals:<br>
makeccscript make a cc script from a more familiar expression and preloaded vars
makemustpayccparam makemustpaypkhparam - make eval param from scripts and a destination
getccevalparam get eval param for evalcode
parsemustpayccevalparam parsemustpaypkhevalparam - parse mustpay... params and return scripts
createccevaltx - create a tx with cc inputs and outputs 
tokenv2getutxos - helper to get tokens inputs for a pubkey (like getaddressutxos)

How to work with cc scripts:<br>
The mustpayccparam rpc now accepts a 'cc script' parameter instead of 'amount' parameter.<br>
There is a helper makeccscript rpc to create cc scripts based on a more user friendly expression language:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 makeccscript
usage: makeccscript 'json'
this rpc parses a json with a cc eval expression and user variables and returns a btc-like 'LoadScript' and 'AmountScript' which are to be passed to makemustpayccparam or makemustpaypkhparam.
The json structure:
{"vars":[VAR1, VAR2,..], "expr":"<expr>"}
Currently available operations in expressions: +,-,/,*,!,<,>,<=,>=,()
Keywords: VAR1,VAR2...,VINAMOUNT,VOUTAMOUNT
Also numeric constants are enabled as expression operands.
Elements in "vars" array must be either integer amount or hex encoded data (hex data reserved for future for now), no more than 5 elements
Please note that a variable EXT_0 is preloaded with cc vin amount.
```
Example:<br>
A cc script to ensure that the cc output amount is decremented by a unit price of 5500 satoshi.
Let's load a unit price into VAR_0 variable and use it in the expression (putting to "vars" array) together with the EXT_0 var which is preloaded with the cc vin amount and calculate the resulting amount as 'EXT_0 - VAR_0':
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS01 makeccscript '{"vars":[{"VAR1":5500}, {"VAR2":"VINAMOUNT"} ], "expr":"VAR2 - VAR1"}'
{
  "LoadScript": "0101027c15ee0102eb",
  "LoadScriptDecoded": "1 5500 OP_LOAD_VAR 2 OP_LOAD_INPUT_AMOUNT",
  "AmountScript": "0102ef0101ef94",
  "AmountScriptDecoded": "2 OP_PUSH_PRELOADED_VAR 1 OP_PUSH_PRELOADED_VAR OP_SUB"
}```
The resulting LoadScript and AmountScript now could be used in makemustpayccparam or makemustpaypkhparam


### Make MustPayCC eval param
`komodo-cli -ac_name=EASSETS01 makemustpayccparam load-script amount-script 'cc-json'` - requires load and amount scripts and condition in json, which are put into MustPayCC parameter


### Make MustPayPKH eval param
`komodo-cli -ac_name=EASSETS01 makemustpaypkhparam load-script amount-script address` - requires load and amount scripts and address, which are put into MustPayPKH parameter 


### Create cc tx with evals
`komodo-cli -ac_name=EASSETS01 createccevaltx 'tx-json'` - allows to create and sign a transaction with cc vins and vouts. The rpc also will add necessary normal vins (plus txfee) if total inputs is less than outputs.
tx-json param:<br>
'{ "vins": [...], "vouts": [...], "vinccs": [...] }'
* 'vins' - vin array in the format: '"vins":[{"hash": prev-tx-hash, "n": prev-utxo-n }, {...}]'<br>
* 'vouts' - vout array in the format: '"vouts":[{"nValue": satoshis, "Destination": address, "cc": condition-in-json }, {...}]'<br>
* 'vinccs' - array of cc used for spending cc utxos, the format is: '"vinccs": [{ "cc": condition-in-json, "sign": true/false }, {..}]'<br>

Why do we need the 'vinccs' array of conditions? It is used to indicate which cc vins we want to sign with the pubkey in the -pubkey komodod param and which vins should not be signed at all (that is, which are locked on a generic eval cc utxo and are spent without signature): note the property "sign" which can be true or false.<br>

### Example of MustPayCC use
This example is to demonstrate how to lock tokens on MustPayCC eval and spend them only if the tx has a vout with a specific pubkey  
To find a token utxo to spend use tokenv2indexkey to get a cc index key for a pubkey and then getaddressutxos to get token utxos:
```
./komodo-cli -ac_name=EASSETS01 tokenv2indexkey 035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db
[
  "Cf56DKdAJt3TC46J9RDCP1eVFRsmwHz6uz",
  "CVaspsYruDTo4juqg3tSBzRLfyiTpA7uqP",
  "CKkbS8tnrJe8Ci3wY3DkDtY6bXm87kjXZW"
]
~/repo/komodo/src/komodo-cli -ac_name=EASSETS01 getaddressutxos '{"addresses":["CVaspsYruDTo4juqg3tSBzRLfyiTpA7uqP"]}'  1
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
Now we need to create MustPayCC eval parameter. Use makemustpayccparam (_please see below the update for makemustpayccparam_):
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS01 makemustpayccparam 1 '{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","code":"9Q","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"}]}'
010000000000000001010202022ea22c80208df5fd61b489c7f178c0feb4060cdeb4994d3e63e06c5a982a7ff828d58160ff81031208008203000401
```
We just created a MustPayCC parameter with a condition (anonymised) which requires that in the spending transaction there must be an output with a eval tokens condition and secp256k1 condition with some public key we would like to. The param also has an amount of 1 satoshi which must be the value of the destination utxo which satisfies the MustPayCC param. We will use this parameter in creation of a transaction to lock tokens on the eval condition. Basically this MustPayCC param requires that this the locked token can be sent to a specific pubkey.

Now let's create a cc transaction to send tokens to MustPayCC eval (0x86). Note the data we got on the previous step to pass in the MustPayCC eval params (with codehex 0x86):
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS01 createccevaltx '{"vins":[{"hash":"f17052a7548287f91c86f7ad48131f0cb6ba17f9d341a9a9628dfed7f0e66823","n":1}],"vouts":[{"nValue":1,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"86","param":"010000000000000001010202022ea22c80208df5fd61b489c7f178c0feb4060cdeb4994d3e63e06c5a982a7ff828d58160ff81031208008203000401"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]}},{"nValue":7,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]}}],"vinccs":[{"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"},{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"}]},"sign":true}]}'
...
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 sendrawtransaction ...
fa0ff3be77881ba96dbd478253297b4b805fa7c296f6eb286be0c1b1c9bb45b6
```
Note the txid of the sent transaction. Also the vout number with the MustPayCC eval is 0. This will be used for the next transaction which will spend this cc output.<br>
You could copy the json above into an online json formatter like https://jsonformatter.curiousconcept.com/ to see it formatted.<br>

Now let's create a transaction to spend the above MustPayCC eval utxo, satisfying to the condition in the eval param:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 createccevaltx '{"vins":[{"hash":"fa0ff3be77881ba96dbd478253297b4b805fa7c296f6eb286be0c1b1c9bb45b6","n":0}],"vouts":[{"nValue":1,"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"}]}}],"vinccs":[{"cc":{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","codehex":"f5","param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"eval-sha-256","codehex":"86"}]},"sign":false}]}'
``` 
We just made a cc tx with an added token vout having a secp256k1 condition with the same pubkey which was used in the MustPayCC param secp256k1 condition. You could try to use another pubkey to see whether such a transaction fails.


How to work with cc scripts:<br>
The mustpayccparam rpc now accepts a 'cc script' parameter instead of 'amount' parameter.<br>
There is a helper makeccscript rpc to create cc scripts based on a more user friendly expression language:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 makeccscript
usage: makeccscript 'json'
this rpc parses a json with a cc eval expression and user variables and returns a btc-like cc script.
The json structure:
{"vars":[val0,val1,..,val5], 
"expr":"<expr>"}
Currently available operations in expressions: +,-,/,*,!,<,>,<=,>=,()
Keywords: VAR_0,...,VAR_5, EXT_0,...,EXT_5
Also numeric constants are enabled as operands.
Elements in "vars" array must be either integer amount or hex encoded data (hex data reserved for future for now), no more than 5 elements
Please note that a variable EXT_0 is preloaded with cc vin amount.
```
Example:<br>
A cc script to ensure that the cc output amount is decremented by a unit price of 5500 satoshi.
Let's load a unit price into VAR_0 variable and use it in the expression (putting to "vars" array) together with the EXT_0 var which is preloaded with the cc vin amount and calculate the resulting amount as 'EXT_0 - VAR_0':
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 makeccscript '{"vars":[ 5500 ], "expr":"EXT_0 - VAR_0"}'
027c15eee0d094 (5500 OP_LOAD_VAR OP_PUSH_EXTERNAL_VAR_0 OP_PUSH_INTERNAL_VAR_0 OP_SUB)
```
The resulting script '027c15eee0d094' now could be used in makemustpayccparam

The mustpayccparam now accepts a cc script instead of 'amount' parameter:
```
~/repo/komodo/src/komodo-cli -ac_name=EASSETS02 makemustpayccparam  027c15eee0d094 '{"type":"threshold-sha-256","threshold":2,"subfulfillments":[{"type":"eval-sha-256","code":"9Q","includeParamInFP":0,"param":"740150e728d6952e949997426158ab92f4a5b67d4f2949ebb1b9c80d91f4a875cd79"},{"type":"secp256k1-sha-256","publicKey":"035d3b0f2e98cf0fba19f80880ec7c08d770c6cf04aa5639bc57130d5ac54874db"}]}'
010107027c15eee0d0940202022ea22c80208df5fd61b489c7f178c0feb4060cdeb4994d3e63e06c5a982a7ff828d58160ff81031208008203000401
```
The resulting hex encoded data now can be used as the MustPayCC eval parameter.
