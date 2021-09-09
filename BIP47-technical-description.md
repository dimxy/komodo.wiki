# BIP47 Spec 'Reusable Payment Codes for Hierarchical Deterministic Wallets', How it Works

BIP47 is an extension of the BIP32 standard, hierarchical wallets. 

BIP32 spec allows for a wallet app user to create many key pairs deterministically derived from the parent key pair. This is needed to increase privacy in blockchain by not reusing addresses in transactions. BIP32 is good to generate addresses for transaction change but it is not clear how to allow for your partners who send you coins make such addresses (without disclosing the master xpub public key).

BIP47 spec solves the above problem by using the 'payment code' concept. 
Its idea is to establish a secure channel between partners (Alice and Bob) by creating by both of them two payment codes with which they could generate deterministically new pubkeys (and addresses) for each new transaction. The secure channel is based on an algorithm ECDH (Diffie-Hellman exchange) to generate a shared secret key to hide from the world the extended pubkey passed to the partner. This extended pubkey is used by both sides deterministically to derive new address for a new transaction. This derivation schema is unique for each pair of partners, so knowing the extended pubkey for one pair won't allow to reveal pubkeys for another pair (in comparison to BIP32 where a single parent xpub gives derivation of all child pubkeys).

What is ECDH (Elliptic Curve Diffie-Hellman)? ECDH allows to generate a shared secret for two key pairs (this is a feature of the sec256k1 library existing bitcoin-based chains). Alice needs her private key and Bob's pubkey and Bob respectively needs his private key and Alice pubkey. With this info they can create the same shared key, each locally, without sending any other messages over the net.


    