# Web3.eth.contract

The web3.eth.Contract package makes it easy to interact with smart contracts on the blockchain. When you create a new contract object you give it the json interface of the respective smart contract and web3 will auto convert all calls into low level ABI calls over RPC for you. This allows you to interact with smart contracts as if they were JavaScript objects.

#### Checks
- Create a new contract instance by doing the following
```
new web3.eth.Contract(ABI, CONTRACT_ADDRESS);
```

### deploy

```
```