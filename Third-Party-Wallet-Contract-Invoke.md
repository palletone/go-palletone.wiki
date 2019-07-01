## 合约调用交易的模型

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