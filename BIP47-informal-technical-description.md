# BIP47 Spec 'Reusable Payment Codes for Hierarchical Deterministic Wallets', How it Works

BIP47 is an extension of the BIP32 standard, hierarchical wallets. 

BIP32 spec allows for a wallet app user to create many key pairs deterministically derived from the parent key pair. This is needed to increase privacy in blockchain by not reusing addresses in transactions. BIP32 is good to generate addresses for transaction change but it is not clear how to allow for your partners who send you coins make such addresses (without disclosing the master xpub public key).

BIP47 spec solves the above problem by using the 'payment code' concept. 
Its idea is to establish a secure channel between partners (Alice and Bob) by creating by each participant a payment code with which they could generate deterministically new pubkeys (and addresses) for each new transaction. This secure channel is set by generating a shared secret key with an ECDH algorithm (Diffie-Hellman key exchange). This shared secret key is used by Alice to securely send to Bob Alice's payment code with an extended pubkey and subsequent values to derive new pubkeys. This extended pubkey and the correspondent privkey is used by both sides to derive a new address for a new transaction. As the extended pubkey is created unique for each pair of partners, knowing the extended pubkey for one pair won't allow to trace pubkeys for another user pair (in comparison to BIP32 where a single parent xpub in a wallet is used to derive all child pubkeys and its lost allows to connect all of them losing privacy).

Exchange of info happens in the blockchain by sending a transaction to a special notification address (obtained from the payment code) with data in the OP_RETURN output.

Notes that PaymentCode derivation path starts from m/47/... so it won't overlap with BIP32 HD wallet path.

What is ECDH (Elliptic Curve Diffie-Hellman algorithm)? ECDH allows to generate a shared secret for two key pairs (this is a basic feature of the sec256k1 library existing in all bitcoin-based chains). Alice needs her private key and Bob's pubkey and Bob respectively needs his private key and Alice's pubkey. With this info they can create the same shared key on both sides, each doing this locally, without exchanging any other messages over the net.

### How BIP47 protocol works to establish a channel between Alice and Bob for sending transactions 

A payment code actually contains components of an extended pubkey and which is used to generate new pubkeys.

Initially Alice gets Bob's payment code off-the-chain and this is out of scope of the payment protocol.

The next task is to securely transfer Alice's payment code to Bob so they both could generate same pubkeys from the pubkey in the payment code. As Alice has Bob's payment code she can make a notification address from it and sends a notification transaction (using one of her key pairs). She also can make a Bob's pubkey from his payment code and generate the ECDH secret shared key for Alice-Bob key pairs. Alice adds her payment code obscured with the secret key (actually not encrypted but xor-ed it). When Bob receive this transaction he obtains Alice pubkey from the transaction first input and also generate the same secret key and by xor-ing gets Alice's payment code.

Now both Alice and Bob have each other's payment code and they can use the xpub from it as the basic pubkey for this payment channel to derive pubkeys (and addresses from them) for new transactions occurring between both of them. Obviously they both must remember the xpriv for his/her payment codes.

To send a transaction to Bob Alice selects a next unused pubkey derived from Bob's payment code (by any indexing schema). However she does not directly use it. Instead she makes a scalar from that selected pubkey and her privkey

To send transaction from Bob to Alice the process is repeated in backward order: Bob first sends a notification transaction to Alice's notification address to inform her about his payment code

They both use the wallet's BIP32 master key to create payment codes and keys for the secure channel and the master key could be kept private. 

### Some details how key derivation is done at low level
Derivation of a pubkey/privkey from another privkey/publey is done by lib functions secp256k1_ec_privkey_tweak_add and secp256k1_ec_pubkey_tweak_add which add to a privkey and pubkey respectively some scalar value (in BIP32 it is obtained from chain code and child key number). These functions guarantee that if the same value is added to the privkey and pubkey from a key pair those tweaked privkey and pubkey would form a new valid key pair.  


### My questions
BIP47 states that initially Alice gets Bob's payment code and how this is done is out of scope of the payment protocol.
This is not quite well explained in BIP47. Could Bob publish his payment code on a web page or he must pass it to Alice securely off chain? If it is published then Bob's pubkey is revealed. Could derived key be tracked then?
Probably it still can be published, because to derive the next pubkey not only Bob's pubkey is needed but also a secret value used to tweak Bob's pubkey. 

I still think sending Bob's payment code securely, out of BIP47 definitions is a limitation. It would be better if Bob could publish his payment code (or something else) on a web site for anyone to establish a one-to-one payment channel. Could Bob's payment code be detached from his notification address and just generated lately and send back to Alice via the secure channel? That is, Bob would publish not the payment code but a sort of an advertisement with an isolated pubkey, just to establish a secure channel to exchange payment codes.       