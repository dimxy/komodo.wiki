# How to implement Virtual Machine in cc validation code

The concept of VM in the cc validation is based on interpreter of a simple expression language. The expressions will be stored in transactions and the VM will be run for those expressions under blockchain cc validation code. This VM mechanism will allow to implement new cc contacts with no changing the core chain code and add new cc modules to the chain with no hardforks.

### VM-based CC Contract
**Contract Defintion Transaction**
To create a new VM-based contract first a definition tx is created with a set of validation expressions (to be run inside the VM).<br> 
We continue using the funcid concept, so for each funcid an expression is defined. Each tx in a VM-based cc contract should have a funcid with a matched particular expression.

**Contract Instance Transactions**
Next, a contract initialise tx is created which refers the definition tx. We may create one or many initialise txns and by that one or many instances of the same contract are made.
After an initial tx created more subsequent txns could be created during the contract instance lifetime. 
Each cc tx contains a funcid and on adding such a tx to the chain the VM is started with the validation expression (from the definition tx) matching to this funcid from the tx. Along with the validation expression from the definition tx the data from the validated tx is also passed to the VM as a parameter (tx context). If the expression is evaluated to true the validation is treated okay and the transaction is allowed to be added to the chain.

### VM Expression Language
The VM expression language is a simple expression language which allows to access the tx parts and some chain data and make calculations eventually resulting to a bool value. It should use a set of logical, arithmetic, string and array operators and will allow to refer to the inputs and outputs of validated txns, previous txns and some chain parameters (like current height, block params etc), by using keywords and predefined function names.
(I already worked on a [Finite State Machine specification](https://github.com/dimxy/komodo/wiki/Designing-RPC-for-FSM-CC) a year ago and devised then a draft of such expression language. So I use samples from it here)  

**Operators in Expressions**
Supported operators (in priority order):
* `()` grouping operator
* `+, -, /, *` arithmetic operators on numeric operands
* `>, >=, <, <=` comparison operators on numeric operands
* `==, !=` equality operators on any operands
* `&, |, !` logical operators
* `=` assignment operator allows to create and set value of a variable for its further reading in the same expression
* `;` expression separator in multi-expression.

**Possible Operands**<br>
Operands  could be following:
* preset variables which values obtained from the blockchain (like 'CurrentHeight')
* constants defined in expressions
* return values of supported function calls
* other expressions.
If any errors occur in a logical expression, the result of the expression should evaluate to false.

**Blockchain Artefacts used in Expressions**<br>
Blockchain Artefacts are named concepts from the blockchain which can be used in Expressions. Each such concept represents a basic type in Expressions. The following Expression basic types, which derived from the blockchain artefacts, are supported:
'string' - string value
'amount' - amount (numeric)
'address' - blockchain address type
'height' - block height (numeric)
'time' - unix time in seconds (numeric)
'txid' - transaction id
'tx' - transaction object
'TxOut' - a pair of txid and vout number
'Pubkey' - public key
'PubKeySet' - a set of pubkeys (actually a signed json array) which is used to verify signatures in transactions or messages
'JSON' - a json object which values are addressable with a JSON Pointer expression

**Functions in Expressions**<br>
CC functions which may be used in Expressions:
* AddressLatestTxOut(address) - returns the latest txOut for the address
* TransferCoins(sourceAddress, destAddress, amount) - transfers amount of coins on a source address to destination address
* TxOutIsSpent(TxOut) - returns true if txOut is spent
* TxOutAddress(TxOut) - returns address for txOut
* TxOutTime(TxOut) - returns time in seconds for the block where txOut is mined
* TxOutHeight(TxOut) - returns block height where txOut is mined
* TxOutIsCC(TxOut) - returns true if txOut is a cryptocondition
* TxCheckSignature(txid, PubKeySet, M) - checks multiple signatures on a transaction with txid, uses PubKeySet parameter for verification, returns true if at least M signatures are valid
* TxFuncId(tx) returns funcid from the transaction opreturn
* TxCCVinHasPubkey(tx, Pubkey) - returns true if one or more cc vin contains Pubkey
* CCAddressAmount(address) - calculates amount on address taking into account cc transactions. The cc transactions must be valid to be accounted (that is, with ExactAmounts for cc inputs and cc outputs function evaluating to true)
* NormalAddress(Pubkey) - returns normal address for pubkey
* CCAddress(Pubkey) - cc address for pubkey
* AmountForPubkey(address, Pubkey) - returns amount which was sent to this address by the transactions funded with this Pubkey (NOTE: it could be several source pubkeys in the same transaction)
* ChangePubkeySet(PubkeySet, PubkeySetReplacing) - changes a pubkey set using the provided replacement pubkeys, the replacing PubKey set should be signed with majority of pubkeys in the actual PubkeySet
* FindTransactionByFuncId(funcid) - finds a transaction by its marker and funcid symbol in the opreturn output. Used to find arbitary transactions, for example, with json messages inside the opreturn output

**Blockchain Data Preset Variables**<br>
Variables with preset values which are available in Expressions:
* Context - current tx context
* CurrentHeight - chain's current height
* CurrentTime - time of the latest block in seconds, since 1970-01-01 (unix time)
* BlockTime - block generation interval in seconds
* EvalTx - currently validated transaction 

### Not Turing Complete
To prevent gas fee necessity, the expression language is not Turing complete, so loops are not allowed. However, iterators over tx inputs or outputs are supported. This is the only loop-like construct in the language. Iterators allow to apply an expression to the iterated elements and should return a bool value, too.



