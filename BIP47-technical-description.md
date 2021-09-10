# BIP47 Spec 'Reusable Payment Codes for Hierarchical Deterministic Wallets', How it Works

BIP47 is an extension of the BIP32 standard, hierarchical wallets. 

BIP32 spec allows for a wallet app user to create many key pairs deterministically derived from the parent key pair. This is needed to increase privacy in blockchain by not reusing addresses in transactions. BIP32 is good to generate addresses for transaction change but it is not clear how to allow for your partners who send you coins make such addresses (without disclosing the master xpub public key).

BIP47 spec solves the above problem by using the 'payment code' concept. 
Its idea is to establish a secure channel between partners (Alice and Bob) by creating two payment codes with which they could generate deterministically new pubkeys (and addresses) for each new transaction. This secure channel is set by generating a shared secret key on an algorithm ECDH (Diffie-Hellman exchange) to generate a shared secret key to hide from the world the extended pubkey passed to the partner. This extended pubkey is used by both sides deterministically to derive new address for a new transaction. This derivation schema is unique for each pair of partners, so knowing the extended pubkey for one pair won't allow to reveal pubkeys for another user pair (in comparison to BIP32 where a single parent xpub in a wallet is used to derive all child pubkeys and its lost allows to connect all of them losing privacy).

Exchange of info happens in the blockchain by sending a transaction to a special notification address (obtained from the payment code) with data in the OP_RETURN output.

Notes that PaymentCode derivation path starts from m/47/... so it won't overlap with BIP32 HD wallet path.

What is ECDH (Elliptic Curve Diffie-Hellman algorithm)? ECDH allows to generate a shared secret for two key pairs (this is a basic feature of the sec256k1 library existing in all bitcoin-based chains). Alice needs her private key and Bob's pubkey and Bob respectively needs his private key and Alice's pubkey. With this info they can create the same shared key on both sides, each locally, without exchange any other messages over the net.

### How BIP47 protocol works to establish a channel between Alice and Bob to send/receive transactions 

A payment code actually contains a components of an extended pubkey and is used to generate new pubkeys.

BIP47 states that initially Alice gets Bob's payment code and how this is done is out of scope of the payment protocol.
(This is not quite well explained. Could Bob publish his payment code on a web page or he must pass it to Alice securely off chain? Seems it must be done securely because knowing it anyone could trace Bob's pubkeys in Alice-Bob exchange. )

The first task is to securely transfer Alice's payment code to Bob so they both could generate same pubkeys from the pubkey in the payment code. As Alice has Bob's payment code she can make a notification address from it

### My questions
I still think sending Bob's payment code securely, out of BIP47 definitions is a limitation. It would be better if Bob could publish his payment code (or something else) on a web site for anyone to establish a one-to-one payment channel. Could Bob's payment code be detached from his notification address and just generated lately and send back to Alice via the secure channel? That is, Bob would publish not the payment code but a sort of an advertisement with an isolated pubkey, just to establish a secure channel to exchange payment codes.       