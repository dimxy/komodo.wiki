The current implementation for token based cryptocondition contracts (like Gateways, Heir) based on conversion of tokens by tokenconvert rpc is hard to maintain and error-prone. 
Things became even more complicated as the fix for 'fake tokens' was tried to be implemented as every contract transaction needed to be balanced in its token value, otherwise it would be detected as a 'fake tx'.

This is a suggestion for change of this token usage approach.

The conversion of tokens from Assets contract to other contracts will be deprecated. The Assets contract is split into Tokens and Assets contracts. 
Tokens are issued and remain only within the Tokens contract and never should be converted outside.
All business logic is removed from the Tokens contract to other contracts like Assets, Gateways, Heir etc, and the Tokens contract becomes a basis for token support for any other contracts which need tokens.

In a way we may call this Tokens contract as 'bitcoin for tokens' as its sole purpose is only enforcing token issue and transfer.

The Assets contract should contain only basic operations with tokens like create ('c'), transfer tokens ('t') and in future may be burn tokens ('b') and add more tokens ('a').

The Tokens contract should enforce 'fake token' detection (to prevent token injection or leakage) by validating token value balance for token transactions' cc inputs and cc outputs.
To allow enforcing other contracts business logic rules for tokens, the Assets contract should, after applying its own rules, forward token validation call to other contracts' validation code on the basis of eval code in opret of the tx being validated (this is shown in the picture).

![Token cross-contract validation](https://user-images.githubusercontent.com/21120539/50426643-43bbe180-08b5-11e9-8ba8-a1894c180d6d.png)

The Tokens contract should also provide other contracts using tokens with AddTokensInputs() function which would add only valid uxtos  as token inputs (skipping possible fake tx).

For this thing to work, transactions in Tokens contract should have tokenid (assetid) in their opret:

    opret: <evalcode><funcid><tokenid><other contract payload...>

It is also necessary for Tokens contract tokentransfer function to forward all opret data when tokens are transferred.

Other contracts may format opret's additional payload for their needs.

***

The benefits of this Tokens contract would be:
* Unification of token usage across all contracts
* Separation of token address space and other contracts cc address space which avoids the need of balancing cc value in those contracts (contract simplification, error number decreasing).