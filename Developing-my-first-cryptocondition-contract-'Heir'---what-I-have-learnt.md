

### Issue with two AddNormalInputs
FillSell function calls AddNormalInputs two times  at once: 
at the first time it adds txfee, at the second time it adds some coins to pay for tokens.
I have only 2 uxtos in my wallet: for 10,000 and 9 ,0000,000 sat.
Seems my large uxto has been added during the first call and I receive 'filltx not enough utxos' message after the second call.
I think it is better to combine these calls into a single call