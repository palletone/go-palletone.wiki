
There are three steps to sending PTN
1：Create a Transaction
2：sign the Transaction
3：broadcast the signed Transaction
Follow the steps below.

# Console method call：
## Create a trading  createRawTransaction
Parameter format: send address, receive address, quantity, handling fee. For example:
> wallet.createRawTransaction( from, to ,amount ,fee)

For example:
> wallet.createRawTransaction("P1H4uUec5di1wCm8pKGLPxhXM6s7xVutKs9","P1sn5uKz2SBvhcRKtQGEqrpGB7mkf73btd",100,1)
 

After signing the wallet, the transaction is broadcast to the PTN network:
 
## Broadcast trading sendRawTransaction
Parameter format:
> wallet.sendRawTransaction（signedtxstring）

For example:

> wallet.sendRawTransaction("{\"payload\":[{\"inputs\":[
{\"txid\":\"0xdf714994146f1a60d9e63e4ea3c015cd8c77a1cfa23bf96086d7a1332265d777\",\"message_index\":0,\"out_index\":1,\"hash\":\"0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470\",\"signature\":\"0x4079ef31bc2311429a49f506e56063ebe32ef1fef305f5ae9673020664778ff63651a03a9768b823e0df4fa3d5d66f17b9ddce6e8451938d97f64db5b4783d5b44210287ac65fc1c15e851f258509ce73235e1907d3e24ae42abfc9c2e4b074b5e4722\"}
],\"outputs\":[
{\"amount\":10000000000,\"asset\":\"PTN+8000000000000\",\"to_address\":\"P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG\"}
,
{\"amount\":99999956000000000,\"asset\":\"PTN+8000000000000\",\"to_address\":\"P15GK12gMx7Ei979MqSjsi7GgZf5Y2dn66e\"}
]}],\"invoke_request\":{\"ContractAddress\":\"\",\"FunctionName\":\"\",\"Args\":null}}")

Among ：signedtxstring is the wallet end. After receiving the transaction created by wallet.createRawTransaction ,signedtxstring signs it and adds it to the string formed by the signature field. 
# Restful API Method Call
Confirm the address and port on the server side first，The default port is 8545.
Confirm file of ptn-config.toml， HTTPModules = ["net", "web3", "ptn"，"wallet"]   Open a service of wallet resetful.
 
## createRawTransaction
Use the POST method to send the following bodydata to the server address and port，Notice the header field of http Content-Type:application/json  

> {"jsonrpc":"2.0","method":"wallet_createRawTransaction","params":["P15GK12gMx7Ei979MqSjsi7GgZf5Y2dn66e","P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG",30000000,10],"id":1}

The original transaction is obtained after creation, for example:
 
> {
"jsonrpc": "2.0",
"id": 1,
"result": "{\"payload\":[{\"inputs\":[{\"txid\":\"0x3b471090404331dbb0ca668b03ed1aae2f7576ffbd471e8d7bc7ce28a34862cb\",\"message_index\":0,\"out_index\":0,\"hash\":\"0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470\",\"signature\":\"\"}],\"outputs\":[{\"amount\":10000000000,\"asset\":\"PTN\",\"to_address\":\"P1sn5uKz2SBvhcRKtQGEqrpGB7mkf73btd\"},{\"amount\":99999989000000000,\"asset\":\"PTN\",\"to_address\":\"P19kW96FMGRwczYGxyizdAY6mWYLckADZdz\"}]}],\"invoke_request\":{\"ContractAddress\":\"\",\"FunctionName\":\"\",\"Args\":null}}"
}

The signature action is completed by the wallet. The wallet port function has been implemented in the unit test, so we can simulate the action of wallet signature.
find walletapi_test.api ,TestSignHash function，Assign the contents of the result above to test. Note: the private key is also modified accordingly.
Run the test sample to get the signed transaction string.

for example:

> {"payload":[{"inputs":[{"txid":"0x3b471090404331dbb0ca668b03ed1aae2f7576ffbd471e8d7bc7ce28a34862cb","message_index":0,"out_index":0,"hash":"0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470","signature":"0x4079ef31bc2311429a49f506e56063ebe32ef1fef305f5ae9673020664778ff63651a03a9768b823e0df4fa3d5d66f17b9ddce6e8451938d97f64db5b4783d5b44210287ac65fc1c15e851f258509ce73235e1907d3e24ae42abfc9c2e4b074b5e4722"}],"outputs":[{"amount":10000000000,"asset":"PTN","to_address":"P1sn5uKz2SBvhcRKtQGEqrpGB7mkf73btd"},{"amount":99999989000000000,"asset":"PTN","to_address":"P19kW96FMGRwczYGxyizdAY6mWYLckADZdz"}]}],"invoke_request":{"ContractAddress":"","FunctionName":"","Args":null}}

Escape this result and broadcast it as a parameter of ##  Broadcasting transaction  sendRawTransaction:

> {"jsonrpc":"2.0","method":"wallet_sendRawTransaction","params":["{\"payload\":[{\"inputs\":[{\"txid\":\"0x3b471090404331dbb0ca668b03ed1aae2f7576ffbd471e8d7bc7ce28a34862cb\",\"message_index\":0,\"out_index\":0,\"hash\":\"0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470\",\"signature\":\"0x4079ef31bc2311429a49f506e56063ebe32ef1fef305f5ae9673020664778ff63651a03a9768b823e0df4fa3d5d66f17b9ddce6e8451938d97f64db5b4783d5b44210287ac65fc1c15e851f258509ce73235e1907d3e24ae42abfc9c2e4b074b5e4722\"}],\"outputs\":[{\"amount\":10000000000,\"asset\":\"PTN\",\"to_address\":\"P1sn5uKz2SBvhcRKtQGEqrpGB7mkf73btd\"},{\"amount\":99999989000000000,\"asset\":\"PTN\",\"to_address\":\"P19kW96FMGRwczYGxyizdAY6mWYLckADZdz\"}]}],\"invoke_request\":{\"ContractAddress\":\"\",\"FunctionName\":\"\",\"Args\":null}}"],"id":1}

The result looks like this
> {
"jsonrpc": "2.0",
"id": 1,
"result": "0x34bc968196e9822510747b26734889044e403c36574f6c846edaca45b3a5e52e"
}

Result is not all 0, indicating that the sending is successful
 

# Get the PTN test coin  GetPtnTestCoin

Parameter format:
from  Sender address
to    Receiver address
amount limit    Get the upper limit of the test coin，The actual number sent is a random value not greater than this value
password    Sender address password
duration    Unlock address time

## Console Call the instance
> wallet.getPtnTestCoin("P19kW96FMGRwczYGxyizdAY6mWYLckADZdz","P1GBQMq3jSPgTfTDBf2J5mwWWBPHSUtCP8C", "10", "1",10)
 
## Restful API Call the instance
> {"jsonrpc":"2.0","method":"wallet_getPtnTestCoin","params":["P15GK12gMx7Ei979MqSjsi7GgZf5Y2dn66e","P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG","10","1",10],"id":1}



# balance inquiry  getBalance
Parameter is the address to be queried:
> wallet.getBalance(addresss)

## Console Call the instance：
> wallet.getBalance("P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG")

## Restful API Call the instance
> {"jsonrpc":"2.0","method":"wallet_getBalance","params":["P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG"],"id":1}