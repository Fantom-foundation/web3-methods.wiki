# Web3.eth.abi
The web3.eth.abi functions let you encode and decode parameters to ABI. 

### encodeFunctionSignature

This will encode the function name to its ABI signature, which are the first 4 bytes of the sha3 hash of the function name including types.

```
web3.eth.abi.encodeFunctionSignature('setGreeting(string)')
//0xa4136862
```