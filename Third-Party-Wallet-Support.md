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
 ```
type Output struct {
    Value uint64 `json:"value,string"`
    PkScript []byte `json:"pk_script"`
    Asset *Asset `json:"asset"`
}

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
f8bff8bdf8bb80b8b8f8b6e6e58080a00c1b34384212491ac620acc0e410ae4263116744492c6bd873d5b345c70aa60c8080f88cf842841dcd65009976a914974ab0cbcc72da532ea785ef4c6d9f905ecc4c2688ace290400082bb0800000000000000000000009000000000000000000000000000000000f846880163457839c6ba009976a914c15ecb2fc0282a04500d6343b67cc3880100d81588ace290400082bb080000000000000000000000900000000000000000000000000000000080
 ```
这是对未签名交易transcation 结构体进行的rlp编码后，又转换成字符串的结果。

# 三:交易签名
钱包得到原始交易结构体后，首先进行解析。
使用以下接口，讲字符串转换成byte
 ```
decoded, err := hex.DecodeString(hexStr)
 ```

完整的函数例如：
 ```
func decodeHexStr(hexStr string) ([]byte, error) {
    if len(hexStr)%2 != 0 {
        hexStr = "0" + hexStr
    }
    decoded, err := hex.DecodeString(hexStr)
    if err != nil {
        return nil, err
    }
    return decoded, nil}
 ```
调用后得到serializedTx
 ```
serializedTx, err := decodeHexStr(params)
 ```
之后进行rlp解码，得到transcation 

 ```
if err := rlp.DecodeBytes(serializedTx, &tx); err != nil {
    return ptnjson.SignRawTransactionResult{}, errors.New("Params decode is invalid")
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
 
三:广播交易
可以调用如下RPC接口，广播交易。示例如下：
http://123.126.106.82:8545
其中params字段为签名结果字符串。
 ```
{"jsonrpc":"2.0","method":"wallet_sendRawTransaction","params":["f90150a06a155e25b6b72e19e700e26a8a5d8fd66348a49bb6369eb6afcbef41446171a6f9012cf9012980b90125f90122f88cf88ae3a0b11a08725aa65de6f60f4739a516470ef68398d5d0042d503786c521c86b19cb8080b86340e19567e417e6f29a811ca1016beef52ee828941f0b000014498aa66225577969452ae325d6557ea08a7e439315c6599c7f76f1d5c4d8fd816e1919f56e5e56b62103219fe309fe05c95b5515e58dc8937493e0c1da9bbde5e27459e6597c0059a47180f891f846870e35fa931a00009976a91405bb920e316e46f9b639ae3a9f5a130d2cf6386188ace39000000000000000000000000000000000900000000000000000000000000000000080f84788014a670164e6ec009976a91456be6e395cfa5aecf66338814560e95f23ff4dd188ace3900000000000000000000000000000000090000000000000000000000000000000008080"],"id":1}
 ```
广播后，将得到一个 common.Hash 字符串，为该交易的txid。如果为全0 ，则表示广播错误，否则表示广播成功。