# How to interact with the contract

### Part I: How to deploy on Rinkeby
Keep these args in clipboard: `3500,12000,6,18504502,49504020,400`


### Part II: How to confirm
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
