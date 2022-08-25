# Web3.eth

The main package `web3.eth` contains simple API references that can help get certain information about the connected blockchain. 

#### Checks
- RPC - The web3 library requires a connection to the blockchain via RPC to allow interaction.

### getBlockNumber

This will return the current block number.

```
web3.eth.getBlockNumber()
//10169745
```

### transactionBlockTimeout

This defines the amount of new blocks it should wait for until the first confirmation happens.

```
web3.eth.transactionBlockTimeout
//50
```

### transactionConfirmationBlocks

This defines the number of blocks it requires until a transaction is considered confirmed.

```
web3.eth.transactionConfirmationBlocks
//24
```

### getBalance

This returns the current balance of an address.

```
web3.eth.getBalance(address)
//21022571213166010934 (In Wei)
```

* To get in ether
```
balance = await web3.eth.getBalance(address)
web3.utils.fromWei(balance, 'ether')
//21.022571213166010934
```

### getTransaction

This returns the details of a transaction using a transaction hash.

```
web3.eth.getTransaction(TXHASH)
>
{
  blockHash: '0x000020fb000001fbd01e8df0358d9af09e1416af2d626e1c6f61b994cb210414',
  blockNumber: 8911444,
  from: '0x5ea89D6f46be3E783E45D094FF860f353e9C9c0c',
  gas: 400000,
  gasPrice: '202500000000',
  maxFeePerGas: '402500000000',
  maxPriorityFeePerGas: '2500000000',
  hash: '0x3595d3619ef3feef4ebdf25151dfbe8faf7f441d8b23c54c9639762b3dae9dd9',
  input: '0xde6fe4f70000000000000000000000007c860203119ba0b04397f3f76b5f246cdb3e1e7a00000000000000000000000000000000000000000000000000000000000000c0000000000000000000000000000000000000000000000000003aae9f520b645505e38ccfcf3cc86db36b9fa8344d6f6559f3f5cb334fd0ae3789581ac11d92f105b0861a6cb2d8c192872e67f9ca881fd201755a302da1e6049ed683afe1fb93000000000000000000000000000000000000000000000000000000000000001b00000000000000000000000000000000000000000000000000000000000000645119903c000000000000000000000000cdc110ff963e5c4508bedcf5ff7795c9e526dfd5000000000000000000000000c0386d7ce06b4a633cc62f882270b4d6a3bc505c000000000000000000000000000000000000000000000000000000000000650d00000000000000000000000000000000000000000000000000000000',
  nonce: 2134,
  to: '0x41AC5bfA00634576FCa6E11E1932Bd1E5561085d',
  transactionIndex: 0,
  value: '0',
  type: 2,
  accessList: [],
  chainId: '0xfa2',
  v: '0x1',
  r: '0x1949a4c918955921c3dec9e534e584dc36a10e9f2cc2db67ca0b3ff68e5512da',
  s: '0xd42ea2f130ba0b93fe2b6791fb17b14bbad1ffcf79012f1432ff6e9de60cb9f'
}
```

### getTransactionReceipt

This returns the receipt of a transaction using a transaction hash.

```
web3.eth.getTransactionReceipt(TXHASH)
>
{
  blockHash: '0x000020fb000001fbd01e8df0358d9af09e1416af2d626e1c6f61b994cb210414',
  blockNumber: 8911444,
  contractAddress: null,
  cumulativeGasUsed: 162910,
  effectiveGasPrice: 202500000000,
  from: '0x5ea89d6f46be3e783e45d094ff860f353e9c9c0c',
  gasUsed: 162910,
  logs: [],
  logsBloom: '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000',
  status: false,
  to: '0x41ac5bfa00634576fca6e11e1932bd1e5561085d',
  transactionHash: '0x3595d3619ef3feef4ebdf25151dfbe8faf7f441d8b23c54c9639762b3dae9dd9',
  transactionIndex: 0,
  type: '0x2'
}
```

### getChainId

This returns the ChainID of the network of the connected blockchain.

```
web3.eth.getChainId()
//4002
```

### blockHeaderTimeout

This returns the amount of seconds it should wait for “newBlockHeaders” event before falling back to polling to fetch transaction receipt.

```
web3.eth.blockHeaderTimeout
//10
```

### transactionPollingTimeout

This returns the number of seconds Web3 will wait for a receipt which confirms that a transaction was mined by the network. **Note**: If this method times out, the transaction may still be pending.

```
web3.eth.transactionPollingTimeout
//7500
```

### transactionPollingInterval

This returns the number of seconds between Web3 calls for a receipt which confirms that a transaction was mined by the network.

```
web3.eth.transactionPollingInterval
//1000
```

### getPastLogs

This returns the past logs using arguments like address, topics, fromBlock and toBlock (all arguments aren't required). 

```
web3.eth.getPastLogs({
      fromBlock: 8958578,
      address: CONTRACT_ADDRESS,
      topics: [TOPIC0]
    }).then(console.log);
>
[
  {
    address: '0x753E6c49f263Cd34592664dE30F97Ac82DF770f0',
    topics: [
      '0x616ea41f1d25108990ce3315d377a615ededd0a83e4cdd7fa4daafa31a71724b'
    ],
    data: '0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000001548656c6c6f2c204861726468617420616761696e210000000000000000000000',
    blockNumber: 8958578,
    transactionHash: '0x65b313c7bcff2bca024ae01b8cc7bc721c3cae2e234761c3f3d5fda4adda0bce',
    transactionIndex: 0,
    blockHash: '0x00002128000013e6b38c316a5f87d28dd29b6bae9a5af922eada1ff468743cf9',
    logIndex: 0,
    removed: false,
    id: 'log_cb5abb09'
  },{...}]
```

### signTransaction
This method is used to sign transactions (used as a common method for multiple APIs found in different scripts). The functions used here:

- getGasPrice: Returns the current gas price oracle. The gas price is determined by the last few blocks median gas price
- getTransactionCount: Get the number of transactions sent from this address
- signTransaction
- sendSignedTransaction: Sends an already signed transaction

```
  const gas = await tx.estimateGas({ from: account });
  const gasPrice = await web3.eth.getGasPrice();
  const data = tx.encodeABI();
  const nonce = await web3.eth.getTransactionCount(account);

  var options = {
    data,
    gas,
    gasPrice,
    nonce,
    chainId: 4002
  };

  if (contractGas) {
    options.to = myContract.options.address;
  }

  const signedTx = await web3.eth.accounts.signTransaction(options, privateKey);
  const receipt = await web3.eth.sendSignedTransaction(signedTx.rawTransaction);
  console.log(`Transaction hash: ${receipt.transactionHash}`);
//Transaction hash: 0x24c493abd7bba8f0c41a07ed9303fd68038c461202ee814e9af428ee773064eb
```