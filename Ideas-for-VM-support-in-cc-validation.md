# How to implement Virtual Machine in cc validation code

The concept of VM in the cc validation is based on interpreter of a simple expression language. The expressions will be stored in transactions and the VM will be run for those expressions under blockchain cc validation code. This VM mechanism will allow to implement new cc contacts with no changing the core chain code and add new cc modules to the chain with no hardforks.

### VM-based cc contract
To create a new VM-based contract first a definition tx is created with a set of validation expressions (to be run inside the VM).<br> 
We continue using the funcid concept, so for each funcid an expression is defined. Each tx in a VM-based cc contract should have a funcid with a matched particular expression.

Next, a contract initialise tx is created which refers the definition tx. We may create one or many initialise txns and by that one or many instances of the same contract are made.
After initial tx created more subsequent txns could be created during the contract instance lifetime. 
Each cc txns contain funcids and on adding such a tx to the chain a VM is started with the validation expression (from the definition tx) matching to the funcid from the tx.

When the VM is started with a validation expression the data from the validated tx is also passed to the VM as parameters. If the expression evaluated with the VM to true the validation is treated okay and the transaction is allowed to be added to the chain.



 




