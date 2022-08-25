# Web3.eth.iban

The web3.eth.Iban function converts wallet addresses from and to IBAN and BBAN.

### toAddress

Converts a direct IBAN address into a wallet address

```
web3.eth.Iban.toAddress(IBAN)
// 0x00c5496aEe77C1bA1f0854206A26DdA82a81D6D8
```

### toIban

Converts an Ethereum address to a direct IBAN address.

```
web3.eth.Iban.toIban(0x00c5496aEe77C1bA1f0854206A26DdA82a81D6D8)
// XE7338O073KYGTWWZN0F2WZ0R8PX5ZPPZS
```

### Iban

Generates a iban object with conversion methods and validity checks

```
web3.eth.Iban(0x00c5496aEe77C1bA1f0854206A26DdA82a81D6D8)
// Iban { _iban: '0x00c5496aEe77C1bA1f0854206A26DdA82a81D6D8' }
```