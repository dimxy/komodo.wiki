## Generic EvalCodes implementation details

Generic evalcodes are a set of cc eval modules with several params stored in conditions.

### Eval 'must_pay_CC'
Eval 'must_pay_CC' provides that the spending tx has a cc output satisfying this eval 
Params:
* 'condition' (mandatory) - condition in json which must exist in one of the spending transaction's outputs. There is a special keyword 'self' meaning the condition in the current being spent output<br>
* 'validate' (optional) - a simple validation expression that defines some rules on the output<br>
There are some preloaded variables which may be used inside 'values' expressions:  
NEXT_TX - the spending tx. It has nested properties like 'vin' and 'vout' arrays which in turn have properties (like the codebase transaction object has) <br>
THIS_OUTPUT - this output, it is a structure with .nValue and .pubkey properties<br> 
NEXT_OUTPUT - an output in the spending tx which is evalulated, it is a structure with .nValue and .pubkey properties<br> 
* 'amount' (optional) - amount which must be in the spending tx P2PK output. Allowed to have simple expressions on amounts

### Eval 'must_pay_p2pk'
Eval 'must_pay_p2pk' provides that the spending tx must have a normal P2PK output satisfying this eval
Params:
* 'pubkey' (optional) - pubkey which must be in the spending tx P2PK output
* 'amount' (optional) - amount which must be in the spending tx P2PK output

### Examples
Example of EvalAsk cc implemented with generic evalcodes<br>
(to show a proposed expression syntax to edit target condition in 'must_pay_CC')
This EvalAsk cc allows to lock tokens on a 2of2 condition one of which is token itself and another one is itself 2of2 condition defining swap coins for tokens:
  the first must_pay_CC condition provides that some token is spent (THIS_OUTPUT.nValue > NEXT_OUTPUT.nValue) and the spending tx has the same condition in one of its outputs 
  the second must_pay_p2pk condition provides that mypk (pk in vin[0]) must receive coins of value of multiply of spent tokens by token price (500000000 in the validation expression)

```
 {
   type: threshold,
   threshold: 2, 
   subfulfillments: [
     { type: eval, code: EvalTokens }, 
     { type: threshold, 
       threshold: 2,
       subfulfillments: [
         { type: eval, code: must_pay_CC, condition: 'self', 
           validate : 'THIS_OUTPUT.nValue > NEXT_OUTPUT.nValue' },
         { type: eval, code: must_pay_p2pk, 
           validate: 'THIS_OUTPUT.nValue == #/subfulfillments/2/subfulfillments/1/NEXT_OUTPUT.nValue * 500000000 && THIS_OUTPUT.scriptPubKey.pubkey == THIS_TX.vin[0].scriptPubKey.pubkey' }
       ] 
     }
   ]
 }
```

### How to implement
we need:

modify lib cryptoconditions:
 add two new evals must_pay_p2pk and must_pay_CC added as new condition types
 to add params like that above. Those params must be added to fingerprinting
 