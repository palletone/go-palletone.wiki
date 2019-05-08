本文档为在钱包项目方添加Palletone token 交易功能时的开发帮助文档。
本文档示例代码为golang语言。
# 一：相关结构体
palletone 标准交易结构为：
```
type Transaction struct {
    TxMessages []*Message `json:"messages"`
    CertId []byte `json:"cert_id"` // should be big.Int byte
}
```
其中Message 为：
```
type Message struct {
    App MessageType `json:"app"` // message type
    Payload interface{} `json:"payload"` // the true transaction data
}
```
其中 MessageType byte 类型，有以下几种：
```
type MessageType byte
const (
APP_PAYMENT MessageType = iota
APP_CONTRACT_TPL
APP_CONTRACT_DEPLOY
APP_CONTRACT_INVOKE
APP_CONTRACT_STOP
APP_SIGNATURE
APP_DATA
OP_MEDIATOR_CREATE
APP_ACCOUNT_UPDATE
APP_UNKNOW = 99
APP_CONTRACT_TPL_REQUEST = 100
APP_CONTRACT_DEPLOY_REQUEST = 101
APP_CONTRACT_INVOKE_REQUEST = 102
APP_CONTRACT_STOP_REQUEST = 103
)
 ```
Payload 为接口类型，APP_PAYMENT 对应结构体为：
 ```
type PaymentPayload struct {
    Inputs []*Input `json:"inputs"`
    Outputs []*Output `json:"outputs"`
    LockTime uint32 `json:"lock_time"`
}
```
其中 
```
type Input struct {
    SignatureScript []byte `json:"signature_script"`
    Extra []byte `json:"extra" rlp:"nil"` 
    PreviousOutPoint *OutPoint `json:"pre_outpoint"`
}

type Output struct {
    Value uint64 `json:"value,string"`
    PkScript []byte `json:"pk_script"`
    Asset *Asset `json:"asset"`
}

```
其中：OutPoint 为

```
type OutPoint struct {
    TxHash common.Hash `json:"txhash"` // reference Utxo struct key field
    MessageIndex uint32 `json:"message_index"` // message index in transaction
    OutIndex uint32 `json:"out_index"`
}
 ```
其中：common.Hash 为
 ```
const (
    HashLength = 32
)
type Hash [HashLength]byte
 ```
其中Asset为：
 ```
type Asset struct {
    //AssetId 资产类别,前26bit是symbol的base36编码，27-29是Symbol编码后字节长度，30-32bit为AssetType，剩下的是Txid的前12字节
    AssetId AssetId `json:"asset_id"`
    UniqueId UniqueId `json:"unique_id"` // every token has its unique id
    //ChainId uint64 `json:"chain_id"` // main chain id or sub-chain id,read from toml config NetworkId
}
 ```
 ```
const (
    ID_LENGTH = 16
)
type AssetId [ID_LENGTH]byte
type UniqueId [ID_LENGTH]byte
type UniqueIdType byte
  ```
 
# 二：创建交易
创建交易可以按照上述说明，在全节点构造交易结构体。
也可以使用rpc ，向已有节点发起请求，生成交易。
例如，通过postman ，发起以下请求：
http://123.126.106.82:8545(PTN测试网节点)
 ```
{"jsonrpc":"2.0","method":"wallet_createRawTransaction","params":["P1JPJGCQ46z6Y9YTewbwqKaVjXdaGwXA6ST","P1BK1R54Zp9bCPz7e7xT3bQbUHeqA2CbnWA",5,1],"id":1}
  ```
得到结果形如：
 ```
b903047b224d7367436f756e74223a312c22436572744964223a2230222c225061796d656e74223a5b7b22496e646578223a302c22696e70757473223a5b7b227369676e61747572655f736372697074223a22384d495769506d556c414a566a4547484755386378422b5041324565552f4d6730496f637a5142455448453d222c226578747261223a6e756c6c2c227072655f6f7574706f696e74223a7b22747868617368223a22307836316362633165376537643633396162633764666364656364356334643437313663643661643432663133386531626639663135383266343337323339336638222c226d6573736167655f696e646578223a302c226f75745f696e646578223a317d7d5d2c226f757470757473223a5b7b2276616c7565223a22353030303030303030303030303030222c22706b5f736372697074223a2264716b55663355696c3747586f525a6c706b753837672f6748502f706a4b614972413d3d222c226173736574223a2250544e227d2c7b2276616c7565223a223939343939393939343030303030303030222c22706b5f736372697074223a2264716b556f616356787955524e5133534f676435636f7138794b79753132474972413d3d222c226173736574223a2250544e227d5d2c226c6f636b5f74696d65223a307d5d2c2254657874223a6e756c6c2c224d65646961746f724372656174654f7065726174696f6e223a6e756c6c2c224163636f756e745570646174654f7065726174696f6e223a6e756c6c2c225369676e6174757265223a6e756c6c2c22436f6e7472616374496e7374616c6c52657175657374223a6e756c6c2c22436f6e74726163744465706c6f7952657175657374223a6e756c6c2c22436f6e7472616374496e766f6b6552657175657374223a6e756c6c2c22436f6e747261637453746f7052657175657374223a6e756c6c2c22436f6e747261637454706c223a6e756c6c2c22436f6e74726163744465706c6f79223a6e756c6c2c22436f6e7472616374496e766f6b65223a6e756c6c2c22436f6e747261637453746f70223a6e756c6c7d
 ```
这是对未签名交易transcation结构体转换成json后，进行的rlp编码，又转换成字符串的结果。

# 三:交易签名
钱包得到原始交易结构体后，首先进行解析。
将字符串转换成byte数组， 再将byte数组解析到具体的transcation结构，例如：
```
tx := &Transaction{}
err = json.Unmarshal([]byte(txJson), tx)
if err != nil {
    return "", err
}
```

得到原始transcation后，对每一个input 计算hash.

```
hashforsign, err := tokenengine.CalcSignatureHash(mtx, tokenengine.SigHashAll, int(input.MessageIndex), int(input.OutIndex), nil)
```

其中,mtx为transcation，input.MessageIndex 为该input 的MessageIndex，input.OutIndex为该input的OutIndex。
tokenengine.SigHashAll 和BTC 对签名类型的定义一致，为0x1.
tokenengine.CalcSignatureHash 和BTC中的定义一致，可参考。
之后就可以使用私钥对hash签名：

```
signature, _ := crypto.Sign(hash.Bytes(), prvKey)
```

获取签名后，进而获取锁定脚本

```
sign := tokenengine.GenerateP2PKHUnlockScript(signature[0:64], pubKeyBytes)
sigScript  :=  hexutil.Encode(sign)
input.SignatureScript = sigScript 
```
完成签名字段的赋值后,进行rlp编码和转换成字符串，例如：

```
mtxbt, err := rlp.EncodeToBytes(tx)
if err != nil {
    return ptnjson.SignRawTransactionResult{}, err
}
signedHex := hex.EncodeToString(mtxbt)
```
signedHex 即为签名之后的交易字符串，之后的广播交易将使用其作为参数。
 
# 四:广播交易

可以调用如下RPC接口，广播交易。示例如下：
http://123.126.106.82:8545
其中params字段为签名结果字符串。
 ```
{"jsonrpc":"2.0","method":"wallet_sendRawTransaction","params":["f90150a06a155e25b6b72e19e700e26a8a5d8fd66348a49bb6369eb6afcbef41446171a6f9012cf9012980b90125f90122f88cf88ae3a0b11a08725aa65de6f60f4739a516470ef68398d5d0042d503786c521c86b19cb8080b86340e19567e417e6f29a811ca1016beef52ee828941f0b000014498aa66225577969452ae325d6557ea08a7e439315c6599c7f76f1d5c4d8fd816e1919f56e5e56b62103219fe309fe05c95b5515e58dc8937493e0c1da9bbde5e27459e6597c0059a47180f891f846870e35fa931a00009976a91405bb920e316e46f9b639ae3a9f5a130d2cf6386188ace39000000000000000000000000000000000900000000000000000000000000000000080f84788014a670164e6ec009976a91456be6e395cfa5aecf66338814560e95f23ff4dd188ace3900000000000000000000000000000000090000000000000000000000000000000008080"],"id":1}
 ```
广播后，将得到一个 common.Hash 字符串，为该交易的txid。如果为全0 ，则表示广播错误，否则表示广播成功。

# 五:区块相关RPC接口

## 1：查询当前区块高度
```
{"jsonrpc":"2.0","method":"dag_headUnitNum","params":[],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 715
}
```

## 2：根据区块高度查询交易
```
{"jsonrpc":"2.0","method":"dag_getUnitByNumber","params":["207"],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"unit_header\":{\"parents_hash\":[\"0xbe04c91b0fc9cbf7d67cba8c17b1220bb0c8415abf03f4228205e9961bb4990f\"],\"mediator_address\":\"P1JPcfVtDp1LbvPKqZPF781s8yqtfoBKCYA\",\"mediator_pubkey\":\"02413a0d474ed4cbcf89a969e1e0dca79ae9ec620afeb39676cf350e6a33204680\",\"mediator_sign\":\"bf22f941d81ea6009931d1ddb26827f5b01d69f771753b18b1759840ae60bf4a0d8c5c35ffc6281b4579cb6fa3d186b1fcb32c24f57eae43dd965f32abd2115900\",\"groupSign\":\"64b347008d822b185b4b524d65893a9ad9e432dae5ee2ec94a7fa6975fd9f31e74acff0da5b98cf81d84151b0556376072aa25201aac93a08706bc76859ce741\",\"groupPubKey\":\"\",\"root\":\"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421\",\"index\":{\"asset_id\":\"PTN\",\"index\":207},\"extra\":\"\",\"creation_time\":\"2019-05-08T16:40:26.287749602+08:00\"},\"transactions\":[],\"unit_hash\":\"0x1e24811ad751a4440bad841273ee50300de7fc82bcef285e919d629e21386e4e\",\"unit_size\":244}"
}
```

## 3:查询地址的交易历史
首先在配置文件中使能该功能，具体位置为
ptn-config.toml 中
[Dag]配置项下，使能
```
AddrTxsIndex = true
```
需要指出的是，此处默认是不使能的，使能后，需要重新启动gptn才会生效。并且仅记录使能且重启之后的交易，之前的交易不做记录。

RPC 请求格式为：
```
{"jsonrpc":"2.0","method":"wallet_getAddrTxHistory","params":["P1Jp9qTpvERqPhTTwzm4HwvG3AYMnqVUyfm"],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        {
            "tx_hash": "0xc4d08b7b812a5d9e7ded6575ba4bf1f111e84d57c4e8c1194ea4ee6063e28230",
            "tx_size": 364,
            "payment": {
                "inputs": [
                    {
                        "txid": "0xcea081feb800da28aabaf1e964f06cbaed8dfc72558439bdff0a22e42e0978c9",
                        "message_index": 0,
                        "out_index": 1,
                        "unlock_script": "1a88d8fff9f6e69680059e7df1a176f60c9b9597437fb73a83228abdb673da5f47a51725b399d05495a6bac366c1b9ae1ee4a3326e330b02eabff022578bd67e01 02c06e485a0cbccfcdc18dafa91af89865388cc8f14b52c10ec472498edda687fe",
                        "from_address": "P1Jp9qTpvERqPhTTwzm4HwvG3AYMnqVUyfm"
                    }
                ],
                "outputs": [
                    {
                        "amount": 100000000000,
                        "asset": "PTN",
                        "to_address": "P1GDBkAAGktTDTPRUeAZE1KT7HcL3eZ46zc",
                        "lock_script": "OP_DUP OP_HASH160 a6d7d8d67fe54e0da4480fe4708f649c80006d44 OP_EQUALVERIFY OP_CHECKSIG"
                    },
                    {
                        "amount": 663100000000,
                        "asset": "PTN",
                        "to_address": "P1Jp9qTpvERqPhTTwzm4HwvG3AYMnqVUyfm",
                        "lock_script": "OP_DUP OP_HASH160 c3651067bd81a5974773184c5004a462ad9765c8 OP_EQUALVERIFY OP_CHECKSIG"
                    }
                ],
                "locktime": 12
            },
            "data": {
                "main_data": "http://www.bejson.com",
                "extra_data": "P1GDBkAAGktTDTPRUeAZE1KT7HcL3eZ46zc"
            },
            "invoke_request": null,
            "timestamp": "2019-05-08 17:18:12 +0800 CST"
        }
    ]
}
```