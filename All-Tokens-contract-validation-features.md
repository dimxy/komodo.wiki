Here I want to describe currently discovered Komodo token security risks and validation feature to prevent them

Token is a value that represents real world assets.
Tokens are not mined like coins but issued by asset owners and may be transferred or sold to other users.

So what is technically a Komodo token?
Komodo token is actually a value from a number of token uxtos. A token uxto has some value and scriptPubKey with the token eval code (EVAL_TOKENS) cryptocondition. A token is identified with a tokenid which is the txid of the first token transaction (tokenbase). For non-tokenbase token tx tokenid is stored in opreturn vout which is present in every token tx.
Tokenbase transaction also has basic token parameters (name, description and issuer pubkey).
For token validation a Tokens cc contract is reponsible. This validation is triggered when a tx, having the token eval code in its vouts, is added to blockchain.

Tokens may be used with other cc contracts, for this a contract eval code (for instance, EVAL_ASSETS) is added to token vouts what provides that the contract validation is triggered too.

With this token architecture there might be several security risks for tokens when attacker might try to cheat or by pass validation code.

### 
