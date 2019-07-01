## 合约调用交易的模型
###合约交易的结构
    
    对于普通的交易，客户端只构造包含一条message的transcation包含用户解锁其UTXO的签名，HashType为All。不包含合约类型的message。

    而对于合约交易而言，则需要构造至少包含两条message的transcation。第一条为转移token的message，后续为合约调用的message。

    具体有多少条Msg不确定，但是在Msg0的签名时，HashType决定了客户端发现的Request有多少条Msg。用户发起Request后，可以根据这个Request算出一个RequestID，然后陪审团执行后，可能会产生Contract Token的转出，也可能产生RWSet的变化，这些Msg附加到用户发起的Request后面，构成了完整的Tx，根据该新Tx可以计算出最终的TxId。

###合约执行结果的签名

    如果合约执行结果包含了Contract内部持有的Token的转出，那么陪审团需要对该解锁脚本进行签名。如果合约执行结果只包含读写集RWSet，不包含Token的转移，那么需要新建一个SignMsg，该Msg就是陪审团多个成员对Request+RWSet的签名结果。

###HashType的扩展

    如果是普通交易，仍然沿用BTC的HashType定义，该HashType<10  如果HashType>10,那么 HashType-10表示该签名对应的Msg条数。也就意味着一个Tx，最多包含245条Msg，如果多余245条，则验证不通过。

###合约的ID以及初始化

    对于系统合约，我们写死了每个系统合约的ID。合约ID（合约地址）是一个20字节的byte数组，以保证金为例，我们规定0x1为保证金合约的地址，转换为字符串为：PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM 

    对于用户合约，用户发起了部署合约的请求（ContractDeployRequest），截取该RequestID的后20位作为ContractId。   Mediator在收到合约部署请求CDR后，会分配陪审团，并将陪审团成员的公钥，满足签名的数量等记入StateDB。

    陪审员在收到区块信息，得知自己是某合约的陪审团成员时，会创建合约容器实例，并调用Init函数，产生RWSet，产生新的Tx。

###合约的锁定与解锁脚本

    锁定脚本
    扩展OP_CODE，增加OP_JURY_REDEEM_EQUAL，则锁定脚本为：20字节合约地址+OP_JURY_REDEEM_EQUAL

    解锁脚本
    解锁脚本为：Sig1，Sig2，Sig3，（3 ，PK1，PK2，PK3，PK4，4，CHECKMULTISIG），RedeemVersion

    当遇到OP_JURY_REDEEM_EQUAL时，
    如果是用户合约：合约地址和Version出栈，然后查询StateDB，根据合约ID和RedeemVersion，找到对应的陪审团公钥列表和需要多少个签名，从而构造出Jury的RedeemScript，然后判断查询出的Redeem和解锁脚本中的Redeem是否相同。
    如果是系统合约：合约地址和Version出栈，直接返还True。


## 合约的查询
### 合约调用请求是否被执行的查询
### 合约查询函数的调用

## PRC20合约
### 同质化通证创币
### 同质化通证的增发
### 同质化通证的增发权转移
## PRC721合约
### 非同质化通证创币
### 非同质化通证的增发
### 非同质化通证的增发权转移
## 质押挖矿合约
质押挖矿合约地址为：PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，对应Hex为：0x00000000000000000000000000000000000000011C
### 质押PTN
Message0中将想质押的PTN数转账到合约地址PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM,
Message1中调用合约PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，函数名为“PledgeDeposit”，无参数。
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
Message0为自己转给自己PTN，Input-Output为手续费,
Message1中调用合约PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM，函数名为“PledgeWithdraw”，参数1个，为提币金额（Dao）的字符串。
如果用户希望提取全部的质押PTN和分红，那么提币金额为：“all”，如果不是全部提取，则是具体的金额（Dao）的数字字符串。
## 投票合约
### 发起新投票
### 参与投票
### 查看投票结果
### 查看我的投票历史记录
## 代币转网合约