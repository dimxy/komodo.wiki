# FAQ, notes and comments for Marmara Antara module (formely cryptocondition contract)

### How to start a new Marmara PoS chain

The way of starting Marmara proof-of-stake basic two-node chain is similar to running conventional Komodo PoS chains (described here: https://developers.komodoplatform.com/basic-docs/antara/antara-setup/antara-customizations.html#ac-staked)
But as Marmara chains have customized staking features starting of a Marmara chain differs.

The start process:
* Run only the first node with Marmara staking parameters (-ac_marmara=1 -ac_staked=75) and with no '-gen' parameter, example:
```./komodod -ac_name=MARMARA1 -ac_supply=100000 -ac_cc=2 -bind=<your-ip> -addressindex=1 -spentindex=1 -port=<your-port> -ac_marmara=1 -ac_staked=75 -ac_reward=100000000 -debug=marmara-1 &```
* Create a new key for the first node
```
./komodo-cli -ac_name=MARMARA1 getnewaddress
```
The command outputs 'new-address'
```
* Run validateaddress command returning the pubkey
```
./komodo-cli -ac_name=MARMARA1 validateaddress 'new-address'
```
* Find the pubkey in the output and restart the first node with 'pubkey':
```
./komodo-cli -ac_name=MARMARA1 stop
./komodod -ac_name=MARMARA1 -ac_supply=100000 -ac_cc=2 -bind='first-node-ip' -addressindex=1 -spentindex=1 -port='your-port' -ac_marmara=1 -ac_staked=75 -ac_reward=100000000 -debug=marmara-1 -pubkey='pubkey' &
```

