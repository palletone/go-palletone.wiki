# 存证接口对接文档

## 存入Hash和附件字段

Restful API 调用方法 首先确认服务器端的地址和端口，端口默认是8545.

确认ptn-config.toml 文件中：

> ​     HTTPModules = ["net", "web3", "ptn"，"wallet"] 开启wallet resetful 服务
>
> ​     TextFileHashIndex = true                                    开启TextFileHashIndex

createProofTransaction 使用POST 方法，将以下bodydata 发送到服务器地址和 端口，注意http 头部字段Content-Type:application/json

参数定义

> from    交易发起方 （实际部署后将账户地址告知）
>
> proof    上链文件哈希值
>
> extra      附加字段 随proof一同上链
>
> fee        交易手续费
>
> outputs  交易的输出
>
> address  交易接受方（实际部署后将账户地址告知）
>
> amount  转账金额
>
> locktime  锁定脚本时间（固定值）
>
> id             区块链内部标记（固定值）

```json
{"jsonrpc":"2.0","method":"wallet_createProofTransaction","params":["{\"from\":\"P1D9cHbWtMv2z5p5bRGjkgZyYexXLfbwVyi\",\"proof\":\"4defe00d58e12e97c801cf4a4d374dcb85aaccd42cd390bfa06d2df56fb946cb\",\"extra\":\"存证\",\"fee\":0,\"outputs\":[{\"address\":\"P18fFNCL4ttws9p1TgswWvENKss1YVhrBXw\",\"amount\": 0.0001}],\"locktime\":12}",""],"id":1}
```

返回结果

> result为 这笔交易的哈希值(transactionHash)

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "0xa48ca8136b365b3d134d458d4f2749a7cfcadacb8a5c8f73f8522387957599bc"
}
```

![1547714244761](C:\Users\Todd\AppData\Roaming\Typora\typora-user-images\1547714244761.png)



## 查询存证后区块等信息

 getFileInfo

参数格式

```json
{"jsonrpc":"2.0","method":"wallet_getFileInfo","params":[
	"0xa48ca8136b365b3d134d458d4f2749a7cfcadacb8a5c8f73f8522387957599bc"],"id":1}
```

> 参数查询可以为文件哈希和交易哈希
>
> 可以通过 filehash或transactionhash  进行查询

返回结果

> unithash   区块哈希值
>
> unitindex  区块高度
>
> parentshash  上一个区块哈希值
>
> transactionhash  交易哈希值
>
> timestamp  时间戳
>
> filehash   文件哈希值
>
> extradata  附加字段
>
> 备注:如果用户多次进行上链可返回每次上链区块信息内容

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "[{\"unit_hash\":\"0x754ce24d2f5bdc43d4a63423da2c52a0fd4c63315106dc5b536f0868d10c0d4c\",\"unit_index\":143,\"parents_hash\":\"0x3680bd7eecb372945cc795230405fd1e471ce0f8760aeb7a480f220a4733ff83\",\"transaction_hash\":\"0xa48ca8136b365b3d134d458d4f2749a7cfcadacb8a5c8f73f8522387957599bc\",\"timestamp\":\"2019-01-17 15:27:51\",\"file_hash\":\"4defe00d58e12e97c801cf4a4d374dcb85aaccd42cd390bfa06d2df56fb946cb\",\"extra_data\":\"存证\"}]"
}
```

![1547717332502](C:\Users\Todd\AppData\Roaming\Typora\typora-user-images\1547717332502.png)



文件多次上链返回结果

![1547717255892](C:\Users\Todd\AppData\Roaming\Typora\typora-user-images\1547717255892.png)



