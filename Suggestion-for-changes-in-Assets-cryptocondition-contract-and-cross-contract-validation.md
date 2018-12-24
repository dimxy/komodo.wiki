The current implementation for token based cryptocondition contracts (like Gateways, Heir) based on conversion of tokens by tokenconvert rpc is hard to maintain and error-prone. 
Things became even more complicated as the fix for 'fake tokens' was tried to be implemented as every contract transaction needed to be balanced in its token value, otherwise it would be detected as a 'fake tx'.

This is a suggestion for change of this token usage approach.

The conversion of tokens will be deprecated.
Tokens are issued and remain only within Assets contract and never should be converted outside.
All business logic is removed from Asset contract to other contracts like Gateways, Heir etc, and Assets contract becomes a basis for token support for their usage in other contracts which need tokens.

In a way we may call this Assets contract as 'bitcoin for tokens' as its sole purpose is only enforcing token issue and transfer.

The Assets should contract contain only basic operations with tokens like create ('c'), transfer tokens ('t') and in future may be burn tokens ('b') and add more tokens ('a').

The Asset contract should enforce 'fake token' detection (to prevent token injection or leakage) by validating token value balance for token transactions' cc inputs and cc outputs.
To allow enforcing other contracts business logic rules for tokens, Assets contract should, after applying its own rules, forward token validation to other contracts' validation code on the basis of eval code in opret of the tx being validated (this is shown in the picture).

![Token cross-contract validation](https://user-images.githubusercontent.com/21120539/50393581-06523980-0779-11e9-956c-2459ad5b5b4d.png)

Assets contract should also provide other contracts using tokens with AddAssetsInputs() function which would add only valid uxtos  as token inputs (skipping possible fake tx).

For this thing to work, transactions in Asset contract should have tokenid (assetd) in their opret:

    opret: <evalcode><funcid><tokenid><other contract payload...>

It is also necessary for Assets tokentransfer function to forward all opret data when tokens are transferred.

Other contracts may format opret's additional payload for their needs.

***

The benefits of this Assets contract would be:
* Other contracts do not need to ensure token balance any more.
* unification of token usage across all contracts
* separation of token address space and other contracts cc address space which avoids the need of balancing cc value in those contracts (contract simplification, error number decreasing)