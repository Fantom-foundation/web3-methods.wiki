# Web3.eth.abi
The web3.eth.abi functions let you encode and decode parameters to ABI. 

### encodeFunctionSignature

This will encode the function name to its ABI signature, which are the first 4 bytes of the sha3 hash of the function name including types.

```
web3.eth.abi.encodeFunctionSignature('setGreeting(string)')
//0xa4136862
```

### encodeEventSignature

This will encode the event name to its ABI signature, which is the sha3 hash of the event name including input types.

```
web3.eth.abi.encodeEventSignature('UpdateGreeting(string)')
//0x616ea41f1d25108990ce3315d377a615ededd0a83e4cdd7fa4daafa31a71724b
```

### encodeParameter

This will encode a parameter based on its type to its ABI representation.

```
web3.eth.abi.encodeParameter('string', 'Hello')
//0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000548656c6c6f000000000000000000000000000000000000000000000000000000
```

### encodeParameters

This will encode multiple parameters based on their type to its ABI representation.

```
web3.eth.abi.encodeParameters(['uint256', 'string'], ['2345675643', 'Hello!'])
//0x000000000000000000000000000000000000000000000000000000008bd02b7b0000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000000648656c6c6f210000000000000000000000000000000000000000000000000000
```

### decodeParameter

This will decode an ABI encoded parameter to its JavaScript type.

```
web3.eth.abi.decodeParameter('string', '0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000548656c6c6f000000000000000000000000000000000000000000000000000000')
//Hello
```