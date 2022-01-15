## Generic EvalCodes implementation details

Generic evalcodes are a set of cc eval modules with several params stored in conditions.

### Eval 'must_pay_CC'
Eval 'must_pay_CC' provides that the spending tx has a cc output satisfying this eval 
Params:
* 'condition' (mandatory) - condition in json which must exist in the spending transaction. There is a special keyword 'self' denoting this output cc 
* 'edit' (optional) - a json array with pairs 'path' and 'value' denoting which properties of the 'condition' must have which values. A 'path' is a json pointer which points to a property inside the condition. For 'values' it is allowed to use simple expressions with +,-,*,- operations on amounts.<br>
There are some preloaded variables which may be used inside 'values' expressions:  
NEXT_TX - the spending tx. It has nested properties like 'vin' and 'vout' arrays which in turn have properties (like the codebase transaction object has) <br>
THIS_OUTPUT - this output, it is a structure with .nValue and .pubkey properties<br> 
NEXT_OUTPUT - an output in the spending tx which is evalulated, it is a structure with .nValue and .pubkey properties<br> 
* 'amount' (optional) - amount which must be in the spending tx P2PK output. Allowed to have simple expressions on amounts
* 'custom' - any user defined value

### Eval 'must_pay_p2pk'
Eval 'must_pay_p2pk' provides that the spending tx must have a normal P2PK output satisfying this eval
Params:
* 'pubkey' (optional) - pubkey which must be in the spending tx P2PK output
* 'amount' (optional) - amount which must be in the spending tx P2PK output

### Examples
Example of EvalAsk cc implemented with generic evalcodes<br>
(to show a proposed expression syntax to edit target condition in 'must_pay_CC')
This EvalAsk cc allows to lock tokens on a 1of2 condition from which the tokens could be spent by one of two paths
  either spent to the same cc condition with another pk, with the same amount (not spent at all)
  partially spent, so the token remainder goes to the same condition and normal amount must exists paid for spent tokens

```
 {
   type: threshold,
   threshold: 2, 
   subfulfillments: [
     { type: eval, code: EvalTokens }, 
     { type: threshold, 
       threshold: 1,
       subfulfillments: [
         // this path allows to recreate EvalAsk with another pk, the token output not spent at all
         { type: eval, code: must_pay_CC, condition: 'self', 
           edit: [ { 'path' : '/subfulfillments/1/pubkey', 'value' : 'NEXT_TX.vin[0].scriptSig.pubkey' } ]
           amount : 'THIS_OUTPUT.nValue' } ] },

         // this path allows to spend token output
         { type: threshold, 
           threshold: 2,
           subfulfillments: [
             // recreate EvalAsk partially spent with same pk
             { type: eval, code: must_pay_CC, condition: 'self', 
               amount : 'THIS_OUTPUT.nValue - #/subfulfillments/2/amount / THIS_OUTPUT.nValue * NEXT_OUTPUT.nValue' } ],
               custom : 500000000 },   // token price
             { type: eval, code: must_pay_p2pk, pubkey: MYPK, 
               amount: NEXT_OUTPUT.nValue * #/subfulfillments/2/subfulfillments/2/subfulfillments/1/custom }
           ] 
         }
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
 