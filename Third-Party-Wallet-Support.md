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
## PTN 地址

地址定义如下：
```
const (
    AddressLength = 21 //byte[0:20] is hash160, byte[20] is AddressType
)
type Address [AddressLength]byte
```
通过以下接口，获取到私钥：
```
ecdsa.GenerateKey(S256(), rand.Reader)
```
此方法来自："crypto/ecdsa"

假设获取到的私钥为：
```
hex格式： 92770582b04e776679e12e0ccb7c7dcc212fe4bc8e1fb6a8f2dc2542094b1466
WIF格式： L28RHfCGRwKs9YPENubKc8UneVvwBvrB71kEAhTL5wo1oM6FdqG5
压缩格式 ：037474ba4c4d5d30e2129404a2a2af4a538f574bd34afa97f17304dced10a23649
```
以hex格式为例，通过以下步骤获取pubKeyHash，进而获取地址：
```
privKeyBytes, _ := hex.DecodeString("92770582b04e776679e12e0ccb7c7dcc212fe4bc8e1fb6a8f2dc2542094b1466")
privKey, _ := crypto.ToECDSA(privKeyBytes)
//获取公钥
pubKey := privKey.PublicKey
//获取压缩公钥
pubKeyBytes := crypto.CompressPubkey(&pubKey)
//Hash160的计算方式为先对公钥进行SHA-256哈希计算，然后再对结果进行RIPEMD-160哈希计算
pubKeyHash := crypto.Hash160(pubKeyBytes)
var aByte Address
//使用base58对公钥hash进行编码，首字节硬编码为"P"
addrStr := "P" + base58.CheckEncode(pubKeyHash, byte(0))

aByte = BytesToAddress([]byte(addrStr))

```
其中，addrStr是地址的字符串格式，对应上述私钥，得到的对应地址为：
```
P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE
```

需要说明的是，PTN地址有三种，单签以P1开头，多签以P3开头，合约地址以PC开头。

## Asset资产（通证）
其中Asset也就是我们说的Token通证，由两个16字节的Byte数组组成：
 ```
type Asset struct {
    AssetId [16]Byte
    UniqueId [16]Byte
}
 ```
 #### AssetId为资产的主要ID
 AssetId中包含了：
 * 资产符号（只允许数字或大写字母，最多5个字符）
 * 资产类型（0同质化通证、1非同质化通证、2投票通证）
 * 小数位数（最多支持18位）
 * UniqueID的类型（0无UniqueID，1序列，2UUID，3自定义，4ASCII码）
 * AssetId唯一标识
 
 要将这么多信息包含到16字节中，采用了以下的编码方法：
 第一个字节0-2位表示符号的长度，3-5位表示资产类型，6-7位结合上后面的3字节，总共26Bit用于存储资产符号的Base36编码。
 第5字节，前3位表示UniqueID的类型，后面5位表示小数位数。
 从第6字节开始，都是AssetID的唯一标识。
 
 PalletOne主网通证定义为：PTN，同质化通证，8位小数，无UniqueID，AssetID全是0。所以其AssetId对于的十六进制就是：
 >0x400082bb080000000000000000000000
 
 因为是同质化通证，UniqueID也全是0，所以完整的PTN Asset Hex为：
 >0x400082bb08000000000000000000000000000000000000000000000000000000
 #### UniqueId为非同质化通证的唯一标识
### Asset的显示
对于PalletOne的平台通证PTN，直接显示为PTN。而对于其他自定义的同质化通证，则显示为：
>[通证符号]+[小数位数的base36编码][（资产类型左移3位+UniqueID类型）构造了1字节，再进行base36编码][AssetId唯一标识的base36编码]

如果是非同质化通证，那么其显示格式为：
>[AssetId字符串]-[UniqueId字符串]

其中UniqueId字符串根据在AssetId中UniqueID类型的不同而不同。
1. 序列，显示为整数
2. UUID，显示标准的UUID字符串，也就是%x-%x-%x-%x-%x格式
3. 自定义，显示为十六进制，不需要0x开头
4. ASCII码,显示对于的ASCII字符
 
# 二：创建交易

## 2.1 查询UTXO
```
根据地址查询UTXO
{"jsonrpc":"2.0","method":"dag_getAddrUtxos","params":["P1Pn45yitddV7qL9EXhPKCkiqkqDjj2mEEn"],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"item\":\"address_utxos\",\"info\":[{\"txid\":\"0xe4e024bdf9c3c650f6feed3836c8d5e6e48fd5cd196270d7e3b147e2dd329213\",\"message_index\":0,\"out_index\":1,\"amount\":99999989900000000,\"asset\":\"PTN\",\"pk_script_hex\":\"0x76a914f9d80fbaaf56c4fadead8c5ab135600610eb1aae88ac\",\"pk_script_string\":\"OP_DUP OP_HASH160 f9d80fbaaf56c4fadead8c5ab135600610eb1aae OP_EQUALVERIFY OP_CHECKSIG\",\"create_time\":\"2019-05-09T11:00:42+08:00\",\"lock_time\":0,\"flag_status\":\"normal\",\"coin_days\":0,\"amount_with_interest\":99999989900000000}]}"
}

获取所有UTXO
{"jsonrpc":"2.0","method":"dag_getAllUtxos","params":[""],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"item\":\"all_utxos\",\"info\":[{\"txid\":\"0xe4e024bdf9c3c650f6feed3836c8d5e6e48fd5cd196270d7e3b147e2dd329213\",\"message_index\":0,\"out_index\":1,\"amount\":99999989900000000,\"asset\":\"PTN\",\"pk_script_hex\":\"0x76a914f9d80fbaaf56c4fadead8c5ab135600610eb1aae88ac\",\"pk_script_string\":\"OP_DUP OP_HASH160 f9d80fbaaf56c4fadead8c5ab135600610eb1aae OP_EQUALVERIFY OP_CHECKSIG\",\"create_time\":\"2019-05-09T11:00:42+08:00\",\"lock_time\":0,\"flag_status\":\"normal\",\"coin_days\":0,\"amount_with_interest\":99999989900000000},{\"txid\":\"0x8042e696c436cc22dc93dbaacfea1ce2a7e41f790c8cf5722e18bcc45db8ea36\",\"message_index\":0,\"out_index\":0,\"amount\":100000000,\"asset\":\"PTN\",\"pk_script_hex\":\"0x76a9143354d50f7d9e62831cbf3ad61b527e79b086e4e488ac\",\"pk_script_string\":\"OP_DUP OP_HASH160 3354d50f7d9e62831cbf3ad61b527e79b086e4e4 OP_EQUALVERIFY OP_CHECKSIG\",\"create_time\":\"2019-05-09T11:00:42+08:00\",\"lock_time\":0,\"flag_status\":\"normal\",\"coin_days\":0,\"amount_with_interest\":100000000},{\"txid\":\"0xe4e024bdf9c3c650f6feed3836c8d5e6e48fd5cd196270d7e3b147e2dd329213\",\"message_index\":0,\"out_index\":0,\"amount\":10000000000,\"asset\":\"PTN\",\"pk_script_hex\":\"0x76a91400847d0c5d39914f26a8061d42c8c4707d8e415688ac\",\"pk_script_string\":\"OP_DUP OP_HASH160 00847d0c5d39914f26a8061d42c8c4707d8e4156 OP_EQUALVERIFY OP_CHECKSIG\",\"create_time\":\"2019-05-09T11:00:42+08:00\",\"lock_time\":0,\"flag_status\":\"normal\",\"coin_days\":0,\"amount_with_interest\":10000000000}]}"
}
```
## 2.2 构造交易对象
交易的基本参数为 发送者，接受者，数量，手续费。根据发送数量和手续费，确定发送者需要花费多少PTN才能满足交易需求。
例如： A发送给B 100个PTN，手续费为1个PTN，则 A 一共需要付出101个PTN
通过rpc 调用请求，见（2.1 ）根据地址查询UTXO，通过贪心算法确定花费哪些UTXO。（贪心算法优先使用余额小的UTXO，如果余额小的UTXO无法满足花费需求，也即小于总输出，则使用大于总输出的UTXO，如果都不满足，则判定余额不足）
选定UTXO后，构造message结构体，再进一步构造transcation 结构体。具体结构体见第一节。

### 2.2.1 构造支付对象
#### 构造锁定脚本
PTN 构造锁定脚本的方式类似与比特币，都使用类Forth脚本语言编写的脚本。
锁定脚本是一个放在一个输出值上的“障碍”，同时它明确了今后花费这笔输出的条件。由于锁定脚本往往含有一个公钥（即比特币地址），在历史上它曾被称作一个脚本公钥代码。
构造锁定脚本之前，会先判断地址类型。PTN目前支持三种地址类型，单签，多签和合约地址，分别对应不同的构造锁定脚本的方式。
对应关系为：
```
common.PublicKeyHash        payToPubKeyHashScript(addr.Bytes())
common.ScriptHash           payToScriptHashScript(addr.Bytes())
common.ContractHash         payToContractHash(addr.Bytes())
```
具体参见tokenengine/internal/txscript/standard.go 中PayToAddrScript 函数。


#### 构造手续费
创建交易时，应当且必须制定交易费用，作为对出块节点的奖励。选择UTXO 时，总的输出数量，应当是包含手续费之后的数值。
例如，amount 为交易输出token数量，Add 方法将fee 和amount 求和，得到最终要输出的amount，并转换成以dao为单位。
例如在gopallet 中，使用以下语句完成上述步骤：
```
daoAmount := ptnjson.Ptn2Dao(amount.Add(fee))
```
### 2.2.2 构造附加数据对象
已golang 语言为例，DataPayload 类型定义为：
```
type DataPayload struct {
	MainData  []byte `json:"main_data"`
	ExtraData []byte `json:"extra_data"`
}
```
定义新的DataPayload 类型
```
textPayload := new(modules.DataPayload)
```
之后对其进行赋值：
```
textPayload.MainData = []byte("MainData")
textPayload.ExtraData = []byte("ExtraData")
```
将其附加到整体的transcation 中：
```
mtx.TxMessages = append(mtx.TxMessages, modules.NewMessage(modules.APP_DATA, textPayload))
```
### 2.2.3 构造合约调用请求对象
用户钱包发起的合约调用申请结构体为
```
type ContractInstallRequestPayload struct {
	TplName        string        `json:"tpl_name"`
	TplDescription string        `json:"tpl_description"`
	Path           string        `json:"install_path"`
	Version        string        `json:"tpl_version"`
	Abi            string        `json:"abi"`
	Language       string        `json:"language"`
	AddrHash       []common.Hash `json:"addr_hash"`
}
```
golang语言赋值语句如下：

```
msgReq := &modules.Message{
		App: modules.APP_CONTRACT_TPL_REQUEST,
		Payload: &modules.ContractInstallRequestPayload{
			TplName:        tplName,
			Path:           path,
			Version:        version,
			AddrHash:       addrHash,
			TplDescription: description,
			Abi:            abi,
			Language:       language,
		},
	}
```
之后将该结构体附加到整体的transcation 中
```
mtx.TxMessages = append(mtx.TxMessages, modules.NewMessage(modules.APP_CONTRACT_TPL_REQUEST, msgReq))
```
### 2.2.4 构造超级节点投票对象

投票类型结构体为：
```
type AccountStateUpdatePayload struct {
	WriteSet []ContractWriteSet `json:"write_set"`
}
其中 ContractWriteSet为:
type ContractWriteSet struct {
	IsDelete bool
	Key      string
	Value    []byte
}
```
构造新的msg
```
VOTED_MEDIATORS  = "VotedMediators"
var mediators map[string]bool //例如：mediators = {"P11xxx":true, "P12xxxx":true}
// map 元素个数最大值不能超过通过api ptn_getChainParameters 获取的配置
// maxMediatorCount: 30   (默认值为30)

	msb, err := json.Marshal(mediators)

	writeVote := modules.AccountStateWriteSet{
		IsDelete: false,
		Key:      constants.VOTED_MEDIATORS,
		Value:    msb,
	}

	accountUpdate := &modules.AccountStateUpdatePayload{
		WriteSet: []modules.AccountStateWriteSet{writeVote},
	}

	msg := &modules.Message{
		App:     modules.APP_ACCOUNT_UPDATE,
		Payload: accountUpdate,
	}
```
其中APP_ACCOUNT_UPDATE 值为7

构造PaymentPayload消息类型，可能是手续费或者其他转账交易。

将msg附加到基础交易之后
```
mtx.TxMessages = append(mtx.TxMessages, modules.NewMessage(modules.APP_ACCOUNT_UPDATE, msg))
```

例如：
从地址P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE发送 100 PTN 到 P12N918eQnxbWj8Yvtz33RDLn3xdCea3u85"
手续费为1PTN，最终构造的原始交易json格式如下：
```
{"messages":[{"app":0,"payload":{"inputs":[{"signature_script":"dqkUp3T7EPUBwDUYveKgRMawSux/Fk+IrA==","extra":"","pre_outpoint":{"txhash":"0x2b049d7aedd25523ffb1d161c957b6cf44f82cad61a77d6036023d4334a0f888","message_index":0,"out_index":1}}],"outputs":[{"value":"10000000000","pk_script":"dqkUDveKey6q31s94CwTm2jgvSdwT5aIrA==","asset":"PTN"},{"value":"98999979600000000","pk_script":"dqkUp3T7EPUBwDUYveKgRMawSux/Fk+IrA==","asset":"PTN"}],"lock_time":0}}],"cert_id":null,"Illegal":false}
```
这笔交易的hash 值是
```
7a941d0a62568488e7eda84ae416adc65bfe9afd3a3121bc6abe76923bb45e23
```
私钥签名结果是：
```
3045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d20
```
加上签名类型是：
```
3045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d2001
```
加入压栈脚本结果是：
```
483045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d200121037474ba4c4d5d30e2129404a2a2af4a538f574bd34afa97f17304dced10a23649
```
将压栈脚本赋值给signature_script,既是签名后的交易结构体，进行序列化之后，即可广播。
## 2.3 交易对象的序列化
因为Message有不同的类型，无法直接对Tx进行rlp编码，所以需要先对每条Message进行rlp编码，然后重新构造新的TxTemp对象，该对象结构如下：
```
type TxTemp struct {
	TxMessages []messageTemp
}
type messageTemp struct {
	App  MessageType
	Data []byte //rlp编码后的Message
}
```
构造好新的TxTemp后再次进行rlp编码，即可得到交易的序列化结果。
//RLP编码有Bug，在struct引用了空指针后，Decode会报错。所以rlp编码时将paymentpayload 类型中的 Input 扁平化处理
type inputTemp struct {
	SignatureScript []byte
	Extra           []byte
	TxHash          common.Hash // reference Utxo struct key field
	MessageIndex    uint32      // message index in transaction
	OutIndex        uint32
}
上述交易(从地址P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE发送 100 PTN 到 P12N918eQnxbWj8Yvtz33RDLn3xdCea3u85")
经过rlp序列化，并且转换成16进制字符串的结果为：
```
f90132f9012ff9012c80b90128f90125f893f891b86b483045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d200121037474ba4c4d5d30e2129404a2a2af4a538f574bd34afa97f17304dced10a2364980a02b049d7aedd25523ffb1d161c957b6cf44f82cad61a77d6036023d4334a0f8888001f88df8438502540be4009976a9140ef78a7b2eaadf5b3de02c139b68e0bd27704f9688ace290400082bb0800000000000000000000009000000000000000000000000000000000f84688015fb7f4f8d434009976a914a774fb10f501c03518bde2a044c6b04aec7f164f88ace290400082bb080000000000000000000000900000000000000000000000000000000080
```
## 2.4 rpc构造交易（请注意，本接口仅限开发时使用，用于比对交易是否构造正确。）
创建交易可以按照上述说明，在钱包端构造交易结构体。
为了开发方便，也可以使用rpc，向已有节点发起请求，生成交易。
（这种方法不适用于钱包的生产环境。）
（这种方法不适用于钱包的生产环境。）
（这种方法不适用于钱包的生产环境。）

例如，通过postman ，发起以下请求：
PTN测试网节点
http://123.126.106.82:8545
 ```json
{"jsonrpc":"2.0","method":"wallet_createRawTransaction","params":["P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE","P1KngL4CVV2aW65ybUZp9PvicrAeHGpcqXF",5000000,1],"id":1}
  ```
得到结果形如：
 ```
f8c0f8bef8bc80b8b9f8b7e6e58080a02b049d7aedd25523ffb1d161c957b6cf44f82cad61a77d6036023d4334a0f8888001f88df8438502540be4009976a9140ef78a7b2eaadf5b3de02c139b68e0bd27704f9688ace290400082bb0800000000000000000000009000000000000000000000000000000000f84688015fb7f4f8d434009976a914a774fb10f501c03518bde2a044c6b04aec7f164f88ace290400082bb080000000000000000000000900000000000000000000000000000000080
 ```
这是对未签名交易transcation结构体进行rlp编码，又转换成字符串的结果。

# 三:交易签名
钱包自行构造transcation后，对每一个input 计算hash.

```
hashforsign, err := tokenengine.CalcSignatureHash(mtx, tokenengine.SigHashAll, int(input.MessageIndex), int(input.OutIndex), nil)
```

其中,mtx为transcation 

input.MessageIndex 为该input 的MessageIndex

input.OutIndex为该input的OutIndex

tokenengine.SigHashAll 和BTC 对签名类型的定义一致，为0x1.

tokenengine.CalcSignatureHash 和BTC中的定义一致，可参考。

具体计算签名方式可参考palletone代码,路径为 tokenengine/internal/txscript/sign.go

注意以下几点:

1:拷贝交易结构体，对PaymentPayload部分字段需要做相应处理；其他message类型不做处理，保持原值。

2:计算相应的msgindex和outindex时，将对应输入的UTXO的锁定脚本赋值给签名字段。

3:对拷贝后的tx 进行rlp编码，之后对其进行crypto.Keccak256(msg) 处理，得到hash运算结果。
上述交易(从地址P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE发送 100 PTN 到 P12N918eQnxbWj8Yvtz33RDLn3xdCea3u85") 的hash 值是
```
7a941d0a62568488e7eda84ae416adc65bfe9afd3a3121bc6abe76923bb45e23
```
之后就可以使用私钥对hash签名，（此处牵涉私钥管理部分，由钱包进行封装，建议使用地址解锁方式得到私钥）：

```
signature, _ := crypto.Sign(hash.Bytes(), prvKey)
//私钥签名结果
//3045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d20
```
其中，crypto.Sign函数使用"github.com/btcsuite/btcd/btcec"中的比特币签名算法。

为了在开发时确认签名结果是否正确，给出一个对字符串签名的实例。
例如，用地址P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE的私钥对字符串 "abcd"进行签名，结果为：
```
0x3045022100f5da1a2b80bb21df106d278d4b8697f63bdd1174676cefd5c07ca66b989713350220526e2ebab082c3d7ef550fa377bfcec72139bc8204fcd593fd0a9b22702605de
```

获取签名后，将hashtype 附加到signature的最后一个字节：
```
sign  =  append(sign, byte(hashType))
//附加签名类型结果
//3045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d2001
```

进而获取压栈脚本，并赋值给签名字段：

```
sigScript, _ := txscript.NewScriptBuilder().AddData(sign).AddData(pubKey).Script()
//构造压栈脚本结果
//483045022100d234dc6062ee10825a26141ee5ae570740051d6eea5eab620991deb88c87554e02203324adeb9865c15e25ec5b742918c177e529930693ee3ffccef9dfc1cccd8d200121037474ba4c4d5d30e2129404a2a2af4a538f574bd34afa97f17304dced10a23649
input.SignatureScript = sigScript 
```
其中，pubKey 由私钥获取：
```
pubKey := privKey.PublicKey
```
完成签名字段的赋值后,目前有两种序列化编码的方式，对应不同的广播交易接口。
第一种：将整个tx进行rlp编码，之后转换成16进制字符串，例如：
```
mtxbt, err := rlp.EncodeToBytes(mtx)
if err != nil {
    return "", err
}
mtxHex := hex.EncodeToString(mtxbt)
```
这种编码处理后，调用wallet_sendRlpTransaction 作为广播交易的接口。


第二种：将整个tx进行json 序列化，之后进行rlp编码和转换成字符串，例如：
```
txJson ,err := tx2JsonTemp(tx)
bytetxjson, err := json.Marshal(txJson)
if err != nil {
	return "", err
}
mtxbt, err := rlp.EncodeToBytes(bytetxjson)
if err != nil {
	return "", err
}
signedHex := hex.EncodeToString(mtxbt)
```
其中，tx2JsonTemp参考dag/modules/transcation_json.go中对应函数。
signedHex 即为签名之后的交易字符串，之后的广播交易将使用其作为参数。
这种编码处理后，使用wallet_sendRawTransaction 作为广播交易的方式。

 
# 四:广播交易

可以调用如下RPC接口，广播交易。示例如下：
http://123.126.106.82:8545
第一种wallet_sendRlpTransaction广播方式：
 ```
{"jsonrpc":"2.0","method":"wallet_sendRlpTransaction","params":["f90131f9012ef9012b80b90127f90124f892f890b86a47304402202e4f5b0da228f5c7b70eda691b2fd2c7c607f5f7b8c0db66669dfc6e18c01f40022073e5ec7d273cec383652aca3f1ac8947d6c1be5240a2f26eef4c0743b44076b50121037474ba4c4d5d30e2129404a2a2af4a538f574bd34afa97f17304dced10a2364980a042a15fa520962c8ac7b085bb0cdd1969320f8c69afb183d9d091551ed92eee148001f88df8438502540be4009976a9140ef78a7b2eaadf5b3de02c139b68e0bd27704f9688ace290400082bb0800000000000000000000009000000000000000000000000000000000f84688015fb7f752d5f9009976a914a774fb10f501c03518bde2a044c6b04aec7f164f88ace290400082bb080000000000000000000000900000000000000000000000000000000080
"],"id":1}
 ```
其中params字段为签名结果字符串。此处仅为示例，该交易已在测试时广播。

第二种wallet_sendRawTransaction广播方式：
 ```
{"jsonrpc":"2.0","method":"wallet_sendRawTransaction","params":["b903687b224d7367436f756e74223a312c22436572744964223a2230222c225061796d656e74223a5b7b22496e646578223a302c22696e70757473223a5b7b227369676e61747572655f736372697074223a22527a424541694165394e416d6b35634b634f325375524c682b576536745378463852776659726278646f44336f394b48487749674970706b4e4e304b7244713543485632316769484d46556e424c566b6254626341484f6155334c314269454249514e30644c704d5456307734684b55424b4b69723070546a31644c303072366c2f467a424e7a74454b493253513d3d222c226578747261223a6e756c6c2c227072655f6f7574706f696e74223a7b22747868617368223a22307862306163616235643635343130646663316462626432353338303934383030636366396464653530363964643831616662303666346164653461373964333466222c226d6573736167655f696e646578223a302c226f75745f696e646578223a317d7d5d2c226f757470757473223a5b7b2276616c7565223a22353030303030303030303030303030222c22706b5f736372697074223a2264716b557a685850374449384b694c7a4c5a333032743667744c75615a2b4b4972413d3d222c226173736574223a2250544e227d2c7b2276616c7565223a223938393939393939383030303030303030222c22706b5f736372697074223a2264716b5570335437455055427744555976654b67524d61775375782f466b2b4972413d3d222c226173736574223a2250544e227d5d2c226c6f636b5f74696d65223a307d5d2c2254657874223a6e756c6c2c224d65646961746f724372656174654f7065726174696f6e223a6e756c6c2c224163636f756e745570646174654f7065726174696f6e223a6e756c6c2c225369676e6174757265223a6e756c6c2c22436f6e7472616374496e7374616c6c52657175657374223a6e756c6c2c22436f6e74726163744465706c6f7952657175657374223a6e756c6c2c22436f6e7472616374496e766f6b6552657175657374223a6e756c6c2c22436f6e747261637453746f7052657175657374223a6e756c6c2c22436f6e747261637454706c223a6e756c6c2c22436f6e74726163744465706c6f79223a6e756c6c2c22436f6e7472616374496e766f6b65223a6e756c6c2c22436f6e747261637453746f70223a6e756c6c7d
"],"id":1}
 ```
广播后，将得到一个 common.Hash 字符串，为该交易的txid。如果为全0 ，则表示广播错误，否则表示广播成功。

# 五:相关RPC接口

## 1：查询当前区块高度
【本接口可以被钱包用于生产环境】
```json
{"jsonrpc":"2.0","method":"dag_headUnitNum","params":[],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": 715
}
```

## 2：根据区块高度查询交易
【本接口可以被钱包用于生产环境】
```json
{"jsonrpc":"2.0","method":"dag_getUnitByNumber","params":["207"],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"unit_header\":{\"parents_hash\":[\"0xbe04c91b0fc9cbf7d67cba8c17b1220bb0c8415abf03f4228205e9961bb4990f\"],\"mediator_address\":\"P1JPcfVtDp1LbvPKqZPF781s8yqtfoBKCYA\",\"mediator_pubkey\":\"02413a0d474ed4cbcf89a969e1e0dca79ae9ec620afeb39676cf350e6a33204680\",\"mediator_sign\":\"bf22f941d81ea6009931d1ddb26827f5b01d69f771753b18b1759840ae60bf4a0d8c5c35ffc6281b4579cb6fa3d186b1fcb32c24f57eae43dd965f32abd2115900\",\"groupSign\":\"64b347008d822b185b4b524d65893a9ad9e432dae5ee2ec94a7fa6975fd9f31e74acff0da5b98cf81d84151b0556376072aa25201aac93a08706bc76859ce741\",\"groupPubKey\":\"\",\"root\":\"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421\",\"index\":{\"asset_id\":\"PTN\",\"index\":207},\"extra\":\"\",\"creation_time\":\"2019-05-08T16:40:26.287749602+08:00\"},\"transactions\":[],\"unit_hash\":\"0x1e24811ad751a4440bad841273ee50300de7fc82bcef285e919d629e21386e4e\",\"unit_size\":244}"
}
```
## 3：根据区块高度区间查询交易
【本接口可以被钱包用于生产环境】
本接口共三个参数，第一个参数表示起始区块高度，第二个参数表示结束区块高度，第三个参数表示资产类型。
例如：
```
{"jsonrpc":"2.0","method":"dag_getUnitsByIndex","params":[1,2,"ptn"],"id":1}

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"item\":\"units\",\"info\":[{\"unit_header\":{\"parents_hash\":[\"0xbd3c2d1c85308fb88ed64d5a1701ece0b4f4b2e17eb7a0f9373989840d94880a\"],\"mediator_address\":\"P163w4Pq4bLaCrqqWzkKNz5VrpWKKfAmp3K\",\"mediator_pubkey\":\"033c59b3e31386cd87a109e6b21aee5b2ba3c54fdcb1156c6233f566b5728ec416\",\"mediator_sign\":\"d90b21a0a21377e7c0a79e0faf73e4c2b27aaed99ff9671802e9e0660c89b44d61e65a45f5c350506b110e817fe978388996f829f6a403665a2883c2fe97a45401\",\"groupSign\":\"1538650ad1b7c211b35093444015ed7f18898b287a2f626150f23f736b1f7dda4f554e48bef36ebbdd3762ff1b6d0fad4c744172b0cf688da99b4584ca8eeb67\",\"groupPubKey\":\"\",\"root\":\"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421\",\"index\":{\"asset_id\":\"PTN\",\"index\":1},\"extra\":\"\",\"creation_time\":\"2019-05-09T15:59:27.22682237+08:00\"},\"transactions\":[],\"unit_hash\":\"0xa833fe12309981dea3407d36a479aeafbd77eb6ad2b1535b76022f07d9ae4b76\",\"unit_size\":243},{\"unit_header\":{\"parents_hash\":[\"0xa833fe12309981dea3407d36a479aeafbd77eb6ad2b1535b76022f07d9ae4b76\"],\"mediator_address\":\"P1BT2zNbZyXQW3kgJjqGJ9ucN4JEVbd9dKk\",\"mediator_pubkey\":\"03c803b0605278c299998d64b602ded6d8c88c898b1ba889a9e464c93e4cb6f0a4\",\"mediator_sign\":\"e75c9851c464dbd70bf86a8ec3d20a7cc6f915818177ea0eb888d00db5a228ba017eaaba68df5a4af3d3576f64a2ca3a9f76d16962dfac0f7d424b2f10f9dede01\",\"groupSign\":\"1a82510a34a593580b8d05358eb680266f14924ffea851f3fe229c12a44369df5b73ef6967bb6678cae0b43e0a050df7e2928f53711eb65da4440334cd1dcb73\",\"groupPubKey\":\"\",\"root\":\"0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421\",\"index\":{\"asset_id\":\"PTN\",\"index\":2},\"extra\":\"\",\"creation_time\":\"2019-05-09T15:59:27.226844027+08:00\"},\"transactions\":[],\"unit_hash\":\"0xdf9708300d28e2b1379d025a5b029290f9cc3d972565b5e12c02b290d70b8cb5\",\"unit_size\":243}]}"
}
```

## 4:查询地址的交易历史
【本接口可以被钱包用于生产环境】
首先在配置文件中使能该功能，具体位置为
ptn-config.toml 中
[Dag]配置项下，使能
```
AddrTxsIndex = true
```
需要指出的是，此处默认是不使能的，使能后，需要重新启动gptn才会生效。并且仅记录使能且重启之后的交易，之前的交易不做记录。

RPC 请求格式为：
``` json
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
## 5:根据交易hash查询交易
根据交易hash查询具体的交易内容
```
{"jsonrpc":"2.0","method":"dag_getTxByHash","params":["0x4b6c6e9d9df89e4dc4d2be210b7d5660fd79b6ac4494861990e013d9230676d9"],"id":1}

结果形如：
"{\"item\":\"transaction_info\",\"info\":{\"tx_hash\":\"0x4b6c6e9d9df89e4dc4d2be210b7d5660fd79b6ac4494861990e013d9230676d9\",\"tx_size\":313,\"payment\":[{\"inputs\":[{\"txid\":\"0xe7ad53e2f339e89e451c0c15bb6751cf7f0feaefbbb1ea34d3a806e464f2842a\",\"message_index\":0,\"out_index\":1,\"unlock_script\":\"3045022100b9087d7e4027bd86c5fb8b8ebb9542d887e35ca2d0bd384193b5701cf8af5d7102207c61586b51c819b5213cd8e60317060a0f5b58835472768a7c370503e4d2ca9601 03cf6ee3ea1f218e3d0ea95e3df2ba1ba9043899e066812c7c1cfd1829bc67f27a\",\"from_address\":\"P1EDfmkRcREb2BBdbi1g96U1VCBLvFNAMPr\"}],\"outputs\":[{\"amount\":300000000000000,\"asset\":\"PTN\",\"to_address\":\"P15f3pTULyrteHLWYtfHRbaWPtuXF1yZWXY\",\"lock_script\":\"OP_DUP OP_HASH160 3312a98690f7c603d5740f8be95447b5689a4405 OP_EQUALVERIFY OP_CHECKSIG\"},{\"amount\":98596999199997998,\"asset\":\"PTN\",\"to_address\":\"P1EDfmkRcREb2BBdbi1g96U1VCBLvFNAMPr\",\"lock_script\":\"OP_DUP OP_HASH160 90fefdd7bf6400dd70666341ff09ad789281a5e2 OP_EQUALVERIFY OP_CHECKSIG\"}],\"locktime\":0,\"number\":0}],\"fee\":100000000,\"account_state_update\":null,\"data\":[],\"contract_tpl\":null,\"contract_deploy\":null,\"contract_invoke\":null,\"contract_stop\":null,\"signature\":null,\"install_request\":null,\"deploy_request\":null,\"invoke_request\":null,\"stop_request\":null,\"unit_hash\":\"0x69db629bc509132a715574c9aa260533433b899265f4af21a5359de805c4cf0b\",\"unit_height\":239201,\"timestamp\":\"2019-07-08T16:14:21+08:00\",\"tx_index\":1},\"hex\":\"\"}"
```
其中列出了交易的发送地址和接收地址

## 6:转账PRC20 资产
构造PRC20的转账transaction时，需要构造两个message，
一个是ptn的message0，SUM(input)-SUM(output)用于支付转账手续费；
一个是token的message1，SUM(input)==SUM(output)。
当二者任一币种余额不足时，构造交易失败。
具体的构造方法，参考internal/ptnapi/walletapi.go 下的
buildRawTransferTx
核心代码如下：
```
        //构造转移Token的Message1
        //从dag中查询可用的token utxo
	utxosToken, err := SelectUtxoFromDagAndPool(dbUtxos, poolTxs, from, tokenId)
	if err != nil {
		return nil, nil, fmt.Errorf("Select utxo err")
	}
	tokenAmount := ptnjson.JsonAmt2AssetAmt(tokenAsset, amount)
        //创建Payment，包括使用贪心算法选择UTXO
	pay2, usedUtxo2, err := createPayment(fromAddr, toAddr, tokenAmount, 0, utxosToken)
	if err != nil {
		return nil, nil, err
	}
	tx.TxMessages = append(tx.TxMessages, modules.NewMessage(modules.APP_PAYMENT, pay2))

```
RPC 请求时，参数格式为：Token资产ID (用getBalance可以查询到)，from地址，to地址，Token数量，手续费(PTN)，附加消息。地址解锁密码通过最后一个参数传输，这里举例为1
```
{"jsonrpc":"2.0","method":"wallet_transferToken","params":["WZY+10RS9E4O64C054ZWLRF","P1GGRyzx38osMCbuqBALq57E5W4kpejnEKE","P1KngL4CVV2aW65ybUZp9PvicrAeHGpcqXF","5","1","hello","1"],"id":1}
```
【本接口wallet_transferToken不可被钱包用于生产环境】

当构造转账交易时，可能需要获取到当前所有token 的列表，或者某一token的详细信息。可通过如下RPC接口获取：
获取所有token信息
【本接口wallet_getAllTokenInfo可以被钱包用于生产环境】
```
{"jsonrpc":"2.0","method":"wallet_getAllTokenInfo","params":[""],"id":1}
```
获取单一token信息
【本接口wallet_getAllTokenInfo可以被钱包用于生产环境】
```
{"jsonrpc":"2.0","method":"wallet_getOneTokenInfo","params":["XBK"],"id":1}
```

需要说明的是，当获取到token的详细信息后，例如：
```
{\"Symbol\":\"WZ1Y\",\"TokenType\":1,\"Status\":0,\"CreateAddr\":\"P1HgK6DLFKt6bvb69LNGMX3er5irBLPUb3b\",\"TotalSupply\":10000,\"SupplyAddr\":\"P17cehjcw1vws24eW8JKny4NVTRqPf27TAV\",\"AssetID\":\"WZ1Y+2088XGP3AVAJQLEYP4O\"}"
```
其中
Symbol表示token简称

TokenType表示token类型  1表示PRC20   2 表示PRC721  3 表示投票   4 表示系统投票。

Status 表示状态   0 表示正常   其他值为异常，预留

CreateAddr  表示创建地址

TotalSupply 表示总供应量

SupplyAddr  表示增发地址

AssetID 表示资产ID，+ 号后面第一位数字表示精度，1-9 表示1-9位精度，a-i 表示10-18位精度


## 7:获取mediator 列表
【本接口可以被钱包用于生产环境】
```
{"jsonrpc":"2.0","method":"mediator_listAll","params":[],"id":1}
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": [
        "P1JvSGZSZA3T7zuVzzpyovsXgeyaYbs3cG8",
        "P1DPjugRkYX6iPWcYsGP2JC6tM6KCv6bg35",
        "P1DYaXsLaTdKzteyx8wKnkbNfca8tyJYMLA",
        "P1EGK87ShMDtZg2Pkib1kfCULsKy71ftPAF",
        "P1HkCtq1vmAej8V3retqzUBFkvVDdSCFB9V"
    ]
}
```
## 8:查询投票结果及是否投票
查询投票结果：
【本接口可以被钱包用于生产环境】
```
{"jsonrpc":"2.0","method":"mediator_listVoteResults","params":[""],"id":1}
{
  P1DPjugRkYX6iPWcYsGP2JC6tM6KCv6bg35: 0,
  P1DYaXsLaTdKzteyx8wKnkbNfca8tyJYMLA: 0,
  P1EGK87ShMDtZg2Pkib1kfCULsKy71ftPAF: 0,
  P1HkCtq1vmAej8V3retqzUBFkvVDdSCFB9V: 0,
  P1JvSGZSZA3T7zuVzzpyovsXgeyaYbs3cG8: 0
}
```
查询某地址之前给那些地址投了票
【本接口可以被钱包用于生产环境】
```
{"jsonrpc":"2.0","method":"mediator_getVoted","params":["P1HkCtq1vmAej8V3retqzUBFkvVDdSCFB9V"],"id":1}
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": []
}
```