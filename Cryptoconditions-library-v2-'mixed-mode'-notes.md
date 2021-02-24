# Cryptoconditions library v2 notes

The cryptoconditions technology () is designed to build logical circuits of cryptographic functions such as validating electronic signatures or preimages.

Komodod team added a 'evalcode' extension to cryptoconditions that provides a condition based on the result of arbitrary code execution. This allows to extend the cryptoconditions technology virtually unlimited.

There have been several implications with the eval code extension that have required cryptoconditions version 2.

A cryptocondition is a pair of a condition and a fulfilment. The condition is an expected result of evaluation of the fulfilment. The fulfilment is a complete cryptocondition structure with all the data required to evaluate the fulfilment. For example, a signature condition contains a pubkey and the corresponding fulfilment contains the same pubkey and the signature. The resulting condition is a small fixed data array with a fingerprint of all sub conditions.
To validate a cryptocondition its fulfilment is validated and it must evaluate to true and the fingerprint is obtained to check against the condition.  
This is similar to the PayToPubkeyHash script pair, where the scriptPubKey has a pubkey hash (condition) and the scriptSig has the pubkey itself and the signature. To validate a P2PKH the signature in the scriptSig is checked with the scriptSig's pubkey, then the hash of the pubkey is checked against the other pubkey's hash in the scriptPubKey.

The condition is the fingerprint which prevents deriving the source fulfilment and improves the security.