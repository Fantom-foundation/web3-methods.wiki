# Web3.utils

This package provides utility functions for Blockchain dapps and other web3.js packages.

### randomHex

```
web3.utils.randomHex(32)
//0x460a9e2840cff1d1d5124741c20fa3dd1e96e3f9aafd7c70a1a5ead463b99c31
```

### isBN

```
var number = new BN(10);
web3.utils.isBN(number)
//true
```

### sha3

```
web3.utils.sha3('234')
//0xc1912fee45d61c87cc5ea59dae311904cd86b84fee17cc96966216f811ce6a79
```

### soliditySha3

```
web3.utils.soliditySha3('234')
//0x61c831beab28d67d1bb40b5ae1a11e2757fa842f031a2d0bc94a7867bc5d26c2
```

### isHex

```
web3.utils.isHex('0xc1912')
//true
```

### isAddress

```
web3.utils.isAddress('0xc1912fee45d61c87cc5ea59dae31190fffff232d')
//true
```

### toChecksumAddress

```
web3.utils.toChecksumAddress('0xc1912fee45d61c87cc5ea59dae31190fffff232d')
//0xc1912fEE45d61C87Cc5EA59DaE31190FFFFf232d
```

### checkAddressChecksum

```
web3.utils.checkAddressChecksum('0xc1912fEE45d61C87Cc5EA59DaE31190FFFFf232d')
//true
```

### toBN(1234)

```
web3.utils.toBN(1234)
>
BN {
  negative: 0,
  words: [ 1234, <1 empty item> ],
  length: 1,
  red: null
}
```

### hexToNumberString

```
web3.utils.hexToNumberString('0xea')
//234
```

### numberToHex

```
web3.utils.numberToHex('234')
//0xea
```

### hexToAscii

```
web3.utils.hexToAscii('0x4920686176652031303021')
//I have 100!
```

### asciiToHex

```
web3.utils.asciiToHex('I have 100!')
//0x4920686176652031303021
```

### hexToBytes

```
web3.utils.hexToBytes('0x000000ea')
// [ 0, 0, 0, 234 ]
```

### bytesToHex

```
web3.utils.bytesToHex([0, 0, 0, 234])
//0x000000ea
```

### toWei

```
web3.utils.toWei('1', 'ether')
//1000000000000000000
```

### fromWei

```
web3.utils.fromWei('1', 'ether')
//0.000000000000000001
```

### padLeft

```
web3.utils.padLeft('0x3456ff', 20)
//0x000000000000003456ff
```



