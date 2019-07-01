## 合约调用交易的模型
### 合约交易的结构
    
对于普通的交易，客户端只构造包含一条message的transcation包含用户解锁其UTXO的签名，HashType为All。不包含合约类型的message。
而对于合约交易而言，则需要构造至少包含两条message的transcation。
* 第一条为转移PTN的PaymentPayload message，
* 第二条（最后一条）为合约调用的ContractInvokeRequestPayload message。
一般的合约调用就2条Message，但是如果要转移自定义Token到合约时，则需要3条Message，甚至更多，总之保证ContractInvokeRequestPayload是最后一条。
```
type ContractInvokeRequestPayload struct {
	ContractId []byte    // 合约ID，20字节
	Args       [][]byte // 要调用的合约函数名和参数列表，第0个是函数名，后面的都是传入该函数的参数，无论函数名还是参数，本质上都是string的数组
	Timeout    uint32   //超时时间，默认设成0
}
```
### 合约调用交易的签名
在构造合约调用交易时，先构造的Message0的Input并没有解锁，只有当整个交易构造完毕后再进行解锁。解锁方法与普通转账相同。
### 合约的ID以及初始化
对于系统合约，我们写死了每个系统合约的ID。合约ID（合约地址）是一个20字节的byte数组，使用version=28对这20个字节按照比特币的地址生成算法生成。
以保证金为例，我们规定0x0000000000000000000000000000000000000001为保证金合约的地址，
转换为字符串合约地址为：
>PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM 

## 合约的查询
### 合约调用请求是否被执行的查询
在APP端签名后的合约调用交易只是一个请求，还没有被服务器执行，所以APP创建的交易的Hash被称为RequestId，使用以下接口可以查询该请求是否已经被区块链执行：

```
{
"jsonrpc":"2.0",
"method":"dag_getTxHashByReqId",
"params":["APP计算出的RequestID"],
"id":1
}
```
如果返回结果形如：
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"item\":\"tx_hash\",\"info\":\"0x36a965550915496d80ff04b2f7ae9ac4a71ed69e8f319f333cd0be5697553ddc\",\"hex\":\"\"}"
}
```
返回结果中的0xXXXXXX就是被执行完成的完整交易Hash,如果还没有被执行，则返回结果为：
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "error": {
        "code": -32000,
        "message": "leveldb: not found"
    }
}
```
### 合约查询函数的调用
合约中的查询函数需要通过JSON API调用来查询。格式为：
```
{
    "jsonrpc":"2.0",
    "method":"contract_ccquery",
    "params":["PC开头的合约地址",["调用的查询函数","查询传入的参数1","查询传入的参数2..."],0,
    "id":1
}
```
## PRC20合约
### 同质化通证创币
### 同质化通证的增发
### 同质化通证的增发权转移
## PRC721合约
### 非同质化通证创币
### 非同质化通证的增发
### 非同质化通证的增发权转移
## 质押挖矿合约
质押挖矿合约地址为：PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，对应Hex为：0x0000000000000000000000000000000000000001
### 质押PTN
* Message0中将想质押的PTN数转账到合约地址PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM,
* Message1中调用合约PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，函数名为“PledgeDeposit”，无参数。
### 查询我的质押状态
调用gptn提供的API：
```
{"jsonrpc":"2.0","method":"contract_ccquery","params":[
	"PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM",["QueryPledgeStatusByAddr","P1XXX你要查询的地址"],0
],"id":1}
```
返回结果如下：
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"NewDepositAmount\":0,\"PledgeAmount\":0,\"WithdrawApplyAmount\":0,\"OtherAmount\":0}"
}
```
其中NewDepositAmount为新质押金额（Dao），PledgeAmount为已质押分红金额（Dao），WithdrawApplyAmount为申请提币金额（Dao），OtherAmount为其他质押金额（Dao），钱包显示时需要转换Dao为PTN
### 质押提币
* Message0为自己转给自己PTN，Input-Output为手续费,
* Message1中调用合约PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，函数名为“PledgeWithdraw”，参数1个，为提币金额（Dao）的字符串。
如果用户希望提取全部的质押PTN和分红，那么提币金额为：“all”，如果不是全部提取，则是具体的金额（Dao）的数字字符串。
## 投票合约
### 发起新投票
### 参与投票
### 查看投票结果
### 查看我的投票历史记录
## 代币转网合约