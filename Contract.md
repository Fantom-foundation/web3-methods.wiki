# Web3.eth.contract

The web3.eth.Contract package makes it easy to interact with smart contracts on the blockchain. When you create a new contract object you give it the json interface of the respective smart contract and web3 will auto convert all calls into low level ABI calls over RPC for you. This allows you to interact with smart contracts as if they were JavaScript objects.

#### Checks
- The [signTransaction(tx)](https://github.com/Fantom-foundation/web3-methods/wiki/Common-Methods#signtransaction) function
- Create a new contract instance by doing the following
```
new web3.eth.Contract(ABI, CONTRACT_ADDRESS);
```

### deploy

This will help deploy a contract to the blockchain.

```
let payload = {
    data: BYTE_CODE,
    arguments: ['Hello!']
};

deployContract = new web3.eth.Contract(ABI);
tx = deployContract.deploy(payload);
signTransaction(tx);
```

### call

This will call a “constant” method and execute its smart contract method without sending any transaction.

```
myContract.methods.greet().call();
//Hello, Hardhat again!
```

### getPastEvents

This will get past events for this contract.

```
myContract.getPastEvents(
    'UpdateGreeting',
    {
      fromBlock: 0,
      toBlock: 'latest'
    },
    function (error, events) {
      if (error) {
        console;
        return;
      }
      for (i = 0; i < events.length; i++) {
        var eventObj = events[i];
        console.log('Event Blocknumber: ', eventObj.blockNumber);
        console.log('Event Data: ' + eventObj.returnValues.greeting);
      }
    }
  );
>
Event Blocknumber:  8925137
Event Data: Hello, Hardhat again!
Event Blocknumber:  8925163
Event Data: Hello, Hardhat!
```

### batchRequest

This is a class to create and execute batch requests.

```
var batch = await new web3.BatchRequest();
batch.add(
  web3.eth.getBalance.request(
    address,
    'latest',
    (error, result) => {
      if (error) console.error(error);
      else console.log('Result: ', web3.utils.fromWei(result, 'ether'));
    }
  )
);
batch.add(
  myContract.methods
    .greet()
    .call.request({ from: account }, (error, result) => {
      if (error) console.error(error);
      else console.log('Result: ', result);
    })
);
batch.execute();
>
Result:  21.022180703191563934
Result:  Hello, Hardhat!
```