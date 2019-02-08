When I joined Komodo team as a cryptocondition contract developer I was assigned my first task: to develop a simple cryptocondion contract 'Heir' allowing to inherit coins or tokens.

### Test chain mining issue
On a test chain consisting from two nodes do not mine on both nodes - the chain might get out of sync


### Issue with two AddNormalInputs call in one tx creation code
FillSell function calls AddNormalInputs two times at once: at the first time it adds txfee, at the second time it adds some coins to pay for tokens. 
I had only 2 uxtos in my wallet: for 10,000 and 9 ,0000,000 sat. Seems my large uxto has been added during the first call and I receive 'filltx not enough utxos' message after the second call. I think it is better to combine these calls into a single call
_to be continued..._