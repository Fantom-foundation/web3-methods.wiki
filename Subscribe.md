# Web3.eth.subscribe

The web3.eth.subscribe function lets you subscribe to specific events in the blockchain.

#### Checks
- Running a file containing web3.eth.subscribe function in the background will help subscribe to upcoming events

```
let options = {
address: CONTRACT_ADDRESS,
topics: [TOPIC0]
};

var subscription = web3.eth
  .subscribe('logs', options, function (error, result) {
    if (!error) console.log(result);
    else console.error(error);
  })
  .on('connected', function (subscriptionId) {
    console.log(subscriptionId);
  })
  .on('data', function (log) {
    console.log(log);
  })
  .on('changed', function (log) {});
>
{
  address: '0x753E6c49f263Cd34592664dE30F97Ac82DF770f0',
  topics: [
    '0x616ea41f1d25108990ce3315d377a615ededd0a83e4cdd7fa4daafa31a71724b'
  ],
  data: '0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000001548656c6c6f2c204861726468617420616761696e210000000000000000000000',
  blockNumber: 10185883,
  transactionHash: '0x01e8c9d239130aa5ff3df6750a7fc758eb289d11ee4fd5721a7f970237c9a96b',
  transactionIndex: 0,
  blockHash: '0x00002b0d0000696d44330522c1936fccc74719a29a2a9c28c41e3737183cba1d',
  logIndex: 0,
  removed: false,
  id: 'log_28d99d2c'
}
{
  address: '0x753E6c49f263Cd34592664dE30F97Ac82DF770f0',
  topics: [
    '0x616ea41f1d25108990ce3315d377a615ededd0a83e4cdd7fa4daafa31a71724b'
  ],
  data: '0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000001548656c6c6f2c204861726468617420616761696e210000000000000000000000',
  blockNumber: 10185883,
  transactionHash: '0x01e8c9d239130aa5ff3df6750a7fc758eb289d11ee4fd5721a7f970237c9a96b',
  transactionIndex: 0,
  blockHash: '0x00002b0d0000696d44330522c1936fccc74719a29a2a9c28c41e3737183cba1d',
  logIndex: 0,
  removed: false,
  id: 'log_28d99d2c'
}
```