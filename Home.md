# How to interact with the contract



## Part I: How to deploy on Rinkeby
### Either use the Truffle with Infura and Metamask
`truffle migrate --compile-all --network rinkeby --reset`  

### Remix  
1. Keep these args in clipboard: `3500,12000,6,18504502,49504020,400`. Select ShipmentContract on the dropdown after you compile, paste the args and create a new one.   
2. Get the gist code https://gist.github.com/lingqingmeng/40749d6a196d9895ca3612fb2d15df5d and put it in remix.
3. [Full Image Link](https://i.imgur.com/0fN19dZ.png)
![preview](https://i.imgur.com/0fN19dZ.png)

## Part II: How to confirm

### Sandboxing or testing/debugging yourself
Run this code  
`const confirmed =  await confirmNext(shipment,owner);`

This will sign a write tx to the blockchain. It also listens to when the value has changed in the form of an event. The event handling code is below. We're able to keep it all within the async/await pattern, so no need for extra overhead for event listeners in react.   

### As Javascript

```
async function confirmNext(shipment,owner) {
  return shipment.increment({from:owner}).then(res => {
    const { tx } = res;
    return web3.eth.getTransactionReceiptMined(tx)
  })
  .then(res => {
    const { data, topics} = res.logs[0];
    const myInputs = [{
      type: 'string',
      name: 'prevString',
      indexed: false
    },{
      type: 'string',
      name: 'currString',
      indexed: false
    }]
    const decoded = web3.eth.abi.decodeLog(myInputs,data,topics);
    const { prevString, currString } = decoded;
    return { prevString, currString };
  })  
}
```
