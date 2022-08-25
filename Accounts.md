# Web3.eth.accounts

The web3.eth.accounts package contains functions to generate wallet accounts and sign transactions and data.

### create

This will generate an account object with private key and public key.
```
web3.eth.accounts.create()
>
{
  address: '0x142C1A4fAAAA261955FC9627D4711D9bFc91bA41',
  privateKey: 'XXXXXX',
  signTransaction: [Function: signTransaction],
  sign: [Function: sign],
  encrypt: [Function: encrypt]
}
```

* Create an account with entropy - This will generate an account object with private key and public key. The argument passed is an entropy -- A random string which should be at least 32 characters.

```
web3.eth.accounts.create('2435@#@#@±±±±!!!!678543213456764321§34567543213456785432134567')
>
{
  address: '0x2eBE9483b04F4d7c3c07697713C42859f51A3D97',
  privateKey: 'XXXXXX',
  signTransaction: [Function: signTransaction],
  sign: [Function: sign],
  encrypt: [Function: encrypt]
}
```

### privateKeyToAccount

This will create an account object from a private key.

```
web3.eth.accounts.privateKeyToAccount(PRIVATE_KEY)
>
{
  address: 'XXXX',
  privateKey: 'XXXXX',
  signTransaction: [Function: signTransaction],
  sign: [Function: sign],
  encrypt: [Function: encrypt]
}
```

### sign

This will sign arbitrary data.

```
web3.eth.accounts.sign('Text', privateKey);
>
{
  message: 'Text',
  messageHash: '0xb018ad431d470f0a7a4f3bc4aa87d270b4f69b91d75c425d604a45846e021e89',
  v: '0x1b',
  r: '0x79c69312a7b0b91509a212e47b09f148269d7b07f8a63bbc6455e1c7f6d03b31',
  s: '0x054a7d6fd751135b9843eb29d6fad8e877327aca924127e405897c0d3cd792d9',
  signature: '0x79c69312a7b0b91509a212e47b09f148269d7b07f8a63bbc6455e1c7f6d03b31054a7d6fd751135b9843eb29d6fad8e877327aca924127e405897c0d3cd792d91b'
}
```

### recover

This will recover the wallet address which was used to sign the given data.

```
signedMessage = web3.eth.accounts.sign('Text', privateKey);
web3.eth.accounts.recover(signedMessage)
//Address displayed here
```

### encrypt

This will encrypt a private key to the web3 keystore v3 standard.

```
web3.eth.accounts.encrypt(privateKey, password);
>
{
  version: 3,
  id: 'c08a435f-b386-4e87-90a0-d4ac781a0e14',
  address: 'XXXX',
  crypto: {
    ciphertext: 'e1451b5250236fdb17292cf5f6a6619e7d071ee8fa8b747dceb7229f91d98a32',
    cipherparams: { iv: '8682395eab68a177b86f11e090ce9734' },
    cipher: 'aes-128-ctr',
    kdf: 'scrypt',
    kdfparams: {
      dklen: 32,
      salt: '03d8ca42ac68249ed8efc2eb0070c3735303cf5577897ea9fb7ca0ddb5cd795a',
      n: 8192,
      r: 8,
      p: 1
    },
    mac: '33fe6fe0a825af5b04b074661f522a38d93d4b32a4d2d7b2c686a1c37ea671e0'
  }
}
```

### decrypt

This will decrypt a keystore v3 JSON, and creates the account

```
encryptedKey = web3.eth.accounts.encrypt(privateKey, password);
web3.eth.accounts.decrypt(encryptedKey, password);
>
{
  address: 'XXXX',
  privateKey: 'XXXX',
  signTransaction: [Function: signTransaction],
  sign: [Function: sign],
  encrypt: [Function: encrypt]
}
```

### wallets
#### create

This will generate one or more accounts in the wallet. If wallets already exist they will not be overridden.

```
web3.eth.accounts.wallet.create(1)
>
<ref *1> Wallet {
  '0': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  },
  _accounts: Accounts {
    currentProvider: [Getter/Setter],
    _requestManager: RequestManager {
      provider: [HttpProvider],
      providers: [Object],
      subscriptions: Map(0) {}
    },
    givenProvider: null,
    providers: {
      WebsocketProvider: [Function: WebsocketProvider],
      HttpProvider: [Function: HttpProvider],
      IpcProvider: [Function: IpcProvider]
    },
    _provider: HttpProvider {
      withCredentials: false,
      timeout: 0,
      headers: undefined,
      agent: undefined,
      connected: false,
      host: 'https://rpc.testnet.fantom.network',
      httpsAgent: [Agent]
    },
    setProvider: [Function (anonymous)],
    setRequestManager: [Function (anonymous)],
    _ethereumCall: {
      getNetworkId: [Function],
      getChainId: [Function],
      getGasPrice: [Function],
      getTransactionCount: [Function],
      getBlockByNumber: [Function]
    },
    wallet: [Circular *1]
  },
  length: 1,
  defaultKeyName: 'web3js_wallet',
  '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  },
  '0xa7777a5d97ae9ce98f92922f0292f41fd0edeac7': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  }
}
```

#### add

This will add an account using a private key or account object to the wallet.

```
web3.eth.accounts.wallet.add(privateKey)
>
{
  address: 'XXXX',
  privateKey: 'XXXXXX',
  signTransaction: [Function: signTransaction],
  sign: [Function: sign],
  encrypt: [Function: encrypt],
  index: 1
}
```

#### remove

This will remove an account from the wallet.

```
web3.eth.accounts.wallet.remove(address)
// true
```

#### encrypt

This will encrypt all wallet accounts to an array of encrypted keystore v3 objects.

```
web3.eth.accounts.wallet.encrypt(password)
>
[
  {
    version: 3,
    id: '8457789e-d7a3-47d9-ade2-1546eeaccb8e',
    address: 'a7777a5d97ae9ce98f92922f0292f41fd0edeac7',
    crypto: {
      ciphertext: '76d345f0990ece5ac02fec93e67f19787709ce042d4be641da395786754f8766',
      cipherparams: [Object],
      cipher: 'aes-128-ctr',
      kdf: 'scrypt',
      kdfparams: [Object],
      mac: 'f88a768145c49bd0589e902f11bdfe56483bc90deaf16a47555e7b8c5bc76202'
    }
  }
]
```

#### decrypt

This will decrypt keystore v3 objects.

```
encryptedWallet = web3.eth.accounts.wallet.encrypt(password);
web3.eth.accounts.wallet.decrypt(encryptedWallet, password);
>
<ref *1> Wallet {
  '0': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  },
  _accounts: Accounts {
    currentProvider: [Getter/Setter],
    _requestManager: RequestManager {
      provider: [HttpProvider],
      providers: [Object],
      subscriptions: Map(0) {}
    },
    givenProvider: null,
    providers: {
      WebsocketProvider: [Function: WebsocketProvider],
      HttpProvider: [Function: HttpProvider],
      IpcProvider: [Function: IpcProvider]
    },
    _provider: HttpProvider {
      withCredentials: false,
      timeout: 0,
      headers: undefined,
      agent: undefined,
      connected: false,
      host: 'https://rpc.testnet.fantom.network',
      httpsAgent: [Agent]
    },
    setProvider: [Function (anonymous)],
    setRequestManager: [Function (anonymous)],
    _ethereumCall: {
      getNetworkId: [Function],
      getChainId: [Function],
      getGasPrice: [Function],
      getTransactionCount: [Function],
      getBlockByNumber: [Function]
    },
    wallet: [Circular *1]
  },
  length: 1,
  defaultKeyName: 'web3js_wallet',
  '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  },
  '0xa7777a5d97ae9ce98f92922f0292f41fd0edeac7': {
    address: '0xA7777a5D97Ae9ce98F92922f0292F41fd0EDeAC7',
    privateKey: '0x2e981cc47fb6b2ad35268b72114c5775015c1ab2a2882e01da7e579b7d6e413c',
    signTransaction: [Function: signTransaction],
    sign: [Function: sign],
    encrypt: [Function: encrypt],
    index: 0
  }
}
```

#### clear

This will securely empty the wallet and removes all its accounts.

```
web3.eth.accounts.wallet.clear()
>
<ref *1> Wallet {
  _accounts: Accounts {
    currentProvider: [Getter/Setter],
    _requestManager: RequestManager {
      provider: [HttpProvider],
      providers: [Object],
      subscriptions: Map(0) {}
    },
    givenProvider: null,
    providers: {
      WebsocketProvider: [Function: WebsocketProvider],
      HttpProvider: [Function: HttpProvider],
      IpcProvider: [Function: IpcProvider]
    },
    _provider: HttpProvider {
      withCredentials: false,
      timeout: 0,
      headers: undefined,
      agent: undefined,
      connected: false,
      host: 'https://rpc.testnet.fantom.network',
      httpsAgent: [Agent]
    },
    setProvider: [Function (anonymous)],
    setRequestManager: [Function (anonymous)],
    _ethereumCall: {
      getNetworkId: [Function],
      getChainId: [Function],
      getGasPrice: [Function],
      getTransactionCount: [Function],
      getBlockByNumber: [Function]
    },
    wallet: [Circular *1]
  },
  length: 0,
  defaultKeyName: 'web3js_wallet'
}
```