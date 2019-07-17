# 指令介绍 API

## 1.PTN rpc接口


### ptn.createRawTransaction      

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.getTransactionsByTxid     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.sendJsonTransaction       

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.cmdCreateTransaction      

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.decodeTx                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.sendRawTransaction        

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.listSysConfig             

- API 说明
- 函数定义
- 参数说明
- 返回值说明


### ptn.getProofTxInfoByHash

- API 说明：在全节点上通过交易hash获取交易路径、默克尔根等验证数据
- 函数定义：GetProofTxInfoByHash
- 参数说明：交易hash
- 返回值说明
```
["uGu/P537+Ty5WBmhxZaDOChLvRQnzrB0Dot+AlSNH5E=", "AQ==", "+QGQ+FGg7QqkrWoINVgaKf18iKt+S1eBy6inpCI3HjK1cyz+076AgICAgICAoFQvvH6IkIJgH2w/dQII+aQ8gChBpuD6le9q5PJ2ZoC7gICAgICAgID5AToxuQE2+QEz+QEu+QErgLkBJ/kBJPiS+JC4akcwRAIgBAGyNmZomi5pTK99mBNGmtRU6Qp2OUxaW892is6yzp8CIFABKqQsoGazicgHzxBt0/q1N8PomfyKMiXOfT1IuwQYASECX0zoOs68SnhAX0YVleP+IgSIqxYZa9SXoxZuTVIpXh+AoB30vWBWRxc6qZT9xsuK/eWxWo7aT6nT9GkiadaCIiYSgID4jfhDhRdIdugAmXapFIcK1xEDi9l1NL017JqJkOd8s4HIiKzikEAAgrsIAAAAAAAAAAAAAACQAAAAAAAAAAAAAAAAAAAAAPhGiAFjRWEPHTcAmXapFKGUHO4MkMpSlF8NvADKcsDo7SbjiKzikEAAgrsIAAAAAAAAAAAAAACQAAAAAAAAAAAAAAAAAAAAAICAgA=="]
```

### ptn.pendingTransactions       

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.signRawTransaction        

- API 说明
- 函数定义
- 参数说明
- 返回值说明


### ptn.getChainParameters        

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.getTokenTxHistory         

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### ptn.proofTransactionByHash

- API 说明：在轻节点上通过交易hash进行SPV验证
- 函数定义：ProofTransactionByHash
- 参数说明：交易hash
- 返回值说明
```
成功：ok
失败：error
超时：timeout
```


### ptn.encodeTx                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明


### ptn.proofTransactionByRlptx

- API 说明：在轻节点上通过交易验证数据进行SPV验证
- 函数定义：ProofTransactionByRlptx
- 参数说明：此参数通过在全节点上ptn.getProofTxInfoByHash命令获取
```
["uGu/P537+Ty5WBmhxZaDOChLvRQnzrB0Dot+AlSNH5E=", "AQ==", "+QGQ+FGg7QqkrWoINVgaKf18iKt+S1eBy6inpCI3HjK1cyz+076AgICAgICAoFQvvH6IkIJgH2w/dQII+aQ8gChBpuD6le9q5PJ2ZoC7gICAgICAgID5AToxuQE2+QEz+QEu+QErgLkBJ/kBJPiS+JC4akcwRAIgBAGyNmZomi5pTK99mBNGmtRU6Qp2OUxaW892is6yzp8CIFABKqQsoGazicgHzxBt0/q1N8PomfyKMiXOfT1IuwQYASECX0zoOs68SnhAX0YVleP+IgSIqxYZa9SXoxZuTVIpXh+AoB30vWBWRxc6qZT9xsuK/eWxWo7aT6nT9GkiadaCIiYSgID4jfhDhRdIdugAmXapFIcK1xEDi9l1NL017JqJkOd8s4HIiKzikEAAgrsIAAAAAAAAAAAAAACQAAAAAAAAAAAAAAAAAAAAAPhGiAFjRWEPHTcAmXapFKGUHO4MkMpSlF8NvADKcsDo7SbjiKzikEAAgrsIAAAAAAAAAAAAAACQAAAAAAAAAAAAAAAAAAAAAICAgA=="]
```
- 返回值说明
```
成功：ok
失败：error
超时：timeout
```

### ptn.syncUTXOByAddr

- API 说明：在轻节点上更新账户的UTXO
- 函数定义：SyncUTXOByAddr
- 参数说明：账户地址
- 返回值说明
```
成功：ok
失败：error
超时：timeout
```

## 2.Personal rpc接口

### personal.listAccounts    

- API 说明
列出当前所有账户
- 函数定义
func (s *PrivateAccountAPI) ListAccounts() []string
- 参数说明
无显式参数
- 返回值说明
列出当前节点所有账户


### personal.newAccount      

- API 说明
创建新账户
- 函数定义
func (s *PrivateAccountAPI) NewAccount(password string) (string, error)
- 参数说明
新账户解锁密码
- 返回值说明
创建结果的PTN地址

### personal.transferPtn     

- API 说明
从一个地址往另一个地址发送PTN
- 函数定义
func (s *PrivateAccountAPI) TransferPtn(from, to string, amount decimal.Decimal, text *string,password string) (*TxExecuteResult, error)
- 参数说明
from:发送地址
to:接收地址
amount:数量
text:附加信息
password:解锁密码
- 返回值说明
传输结果结构体
'''
type TxExecuteResult struct {
  TxContent string      `json:"txContent"`
  TxHash    common.Hash `json:"txHash"`
  TxSize    string      `json:"txSize"`
  TxFee     string      `json:"txFee"`
  Tip       string      `json:"tip"`
  Warning   string      `json:"warning"`
}
'''


### personal.importRawKey    

- API 说明
加载私钥，并创建账户
- 函数定义
func (s *PrivateAccountAPI) ImportRawKey(privkey string, password string) (string, error)
- 参数说明
privkey:hex字符串格式私钥
- 返回值说明
加载账户后的地址

### personal.listWallets     

- API 说明
列出当前所有钱包状态
- 函数定义
func (s *PrivateAccountAPI) ListWallets() []rawWallet
- 参数说明
无显式参数
- 返回值说明
钱包状态结构体
'''
type rawWallet struct {
  URL      string             `json:"url"`
  Status   string             `json:"status"`
  Failure  string             `json:"failure,omitempty"`
  Accounts []accounts.Account `json:"accounts,omitempty"`
}
'''
### personal.lockAccount     

- API 说明
锁定账户
- 函数定义
func (s *PrivateAccountAPI) LockAccount(addrStr string) bool 
- 参数说明
PTN地址
- 返回值说明
锁定结果，成功或者失败

### personal.openWallet      

- API 说明
打开钱包
- 函数定义
func (s *PrivateAccountAPI) OpenWallet(url string, passphrase *string) error
- 参数说明
钱包url，例如：url: "keystore:///home/pallet/go/go-palletone/build/bin/palletone/keystore/UTC--2019-07-17T07-24-39.431596141Z--P17t9CnH73LFzRLnRfL76embkWpCeS7L518"
- 返回值说明
打开钱包结果


### personal.unlockAccount 

- API 说明
解锁账户
- 函数定义
func (s *PrivateAccountAPI) UnlockAccount(addrStr string, password string, duration *uint64) (bool, error)
- 参数说明
addrStr:PTN地址
password:解锁密码
duration:解锁时长
- 返回值说明
解锁结果，成功或失败

## 3.Admin rpc接口

### admin.addCorsPeer          

- API 说明：添加跨域节点
- 函数定义：AddCorsPeer
- 参数说明：
```
"pnode://4373de4b08985dada03b3cfce14aa895494b9104d2b3d62c17b8d704faaaf0bbaccfa00659966c1481754354029d676983ccbf0e70f130f497e27eef73419e37@127.0.0.1:30306"
```
- 返回值说明
```
成功：true
失败：false
```


### admin.peers                

- API 说明：查看当前节点的所有对端节点
- 函数定义：PublicAdminAPI Peers
- 参数说明
- 返回值说明：返回所有当前节点的对端节点


### admin.sleep                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### admin.stopRPC              

- API 说明：停止本节点的RPC服务
- 函数定义：PrivateAdminAPI StopRPC
- 参数说明：无参数
- 返回值说明
```
成功：true
失败：false
```

### admin.addPeer              

- API 说明：添加静态节点
- 函数定义：PrivateAdminAPI AddPeer
- 参数说明
```
"pnode://4373de4b08985dada03b3cfce14aa895494b9104d2b3d62c17b8d704faaaf0bbaccfa00659966c1481754354029d676983ccbf0e70f130f497e27eef73419e37@127.0.0.1:30306"
```
- 返回值说明
```
成功：true
失败：false
```

### admin.corsInfo             

- API 说明：查看本节点的跨域协议
- 函数定义：func (api *PublicAdminAPI) CorsInfo() (*p2p.NodeInfo, error) 
- 参数说明：无参数
- 返回值说明
```
{
  id: "5233abc4336f578fd36673d4b2d9961f3170c407185349ce029f58bfd1d44b32e9a180f65846fd0e5e5a618f92f4bfe15479428e2a4227cd909d43e5204f53c1",
  ip: "0.0.0.0",
  listenAddr: "",
  name: "Gptn/v1.0.1-beta-d2758ff4/linux-amd64/go1.10.1",
  pnode: "pnode://5233abc4336f578fd36673d4b2d9961f3170c407185349ce029f58bfd1d44b32e9a180f65846fd0e5e5a618f92f4bfe15479428e2a4227cd909d43e5204f53c1@0.0.0.0:0",
  ports: {
    discovery: 0,
    listener: 0
  },
  protocols: {
    cors: {
      genesis: "0x4736b6e37813d376d9ba2ba1bdcfb716c20a107fa119ebe72aae0d9009156e31",
      head: "0x7763c1b8d97c57c1a38cc488cd86ccaf4cd4717f1d06555f9dd45a4a6bb38c0f",
      network: 1,
      number: 181
    }
  }
}
```

### admin.addTrustedPeer       

- API 说明：添加可信节点
- 函数定义
- 参数说明
- 返回值说明

### admin.corsPeers            

- API 说明：查看跨域协议下的对端节点
- 函数定义：func (api *PublicAdminAPI) CorsPeers(protocol string) ([]*p2p.PeerInfo, error)
- 参数说明
- 返回值说明：返回所有当前节点跨域协议下的对端节点


### admin.removePeer           

- API 说明：删除对端节点
- 函数定义：func (api *PrivateAdminAPI) RemovePeer(url string) (bool, error)
- 参数说明：无参数
```
"pnode://4373de4b08985dada03b3cfce14aa895494b9104d2b3d62c17b8d704faaaf0bbaccfa00659966c1481754354029d676983ccbf0e70f130f497e27eef73419e37@127.0.0.1:30306"
```
- 返回值说明
```
成功：true
失败：false
```

### admin.startRPC             

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### admin.clearHistory         

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### admin.datadir              

- API 说明
- 函数定义
- 参数说明
- 返回值说明


### admin.nodeInfo             

- API 说明：查看当前节点信息
- 函数定义：func (api *PublicAdminAPI) NodeInfo() (*p2p.NodeInfo, error) 
- 参数说明：无参数
- 返回值说明
```
{
  id: "d6250d040c3569e2f15f1dcd07f3dc0c56bc92736ecab2a57fe16a3d800fd8bbc2e52de8dacba59a0248c5982a4ebc2ed35bd63ad506d80705be681a51ee8d7d",
  ip: "::",
  listenAddr: "[::]:30303",
  name: "Gptn/v1.0.0-beta-47d76baa/linux-amd64/go1.10.1",
  pnode: "pnode://d6250d040c3569e2f15f1dcd07f3dc0c56bc92736ecab2a57fe16a3d800fd8bbc2e52de8dacba59a0248c5982a4ebc2ed35bd63ad506d80705be681a51ee8d7d@[::]:30303",
  ports: {
    discovery: 30303,
    listener: 30303
  },
  protocols: {
    PTN: {
      Index: 61340,
      genesis: "0x6365f3bc9c197b8679821b998da5ee8f88b3db67fdb023250db3d1c2ae0ab1c6",
      head: "0x25996eabf85f42f80aa71b892d67ce8abf264ab88f9702b4e4a93454b78896c9",
      network: 1
    },
    lps: {
      Index: 61340,
      genesis: "0x6365f3bc9c197b8679821b998da5ee8f88b3db67fdb023250db3d1c2ae0ab1c6",
      head: "0x25996eabf85f42f80aa71b892d67ce8abf264ab88f9702b4e4a93454b78896c9",
      network: 1
    }
  }
}
```

### admin.removeTrustedPeer    

- API 说明：删除可信节点
- 函数定义
- 参数说明
- 返回值说明

## 4.DAG rpc接口

### dag.getCommon              

- API 说明：通过key获取数据的接口
- 函数定义：func GetCommon(ctx context.Context, key string) ([]byte, error)
- 请求参数：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getCommon",
    "params":[
	     "gpGlobalProperty"
	    ],
	    "id":1
}
```
- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "7fMtjXfKk0N+1ZP6+30hm0iwZzFjtQpzStRJiPvkOE0="
}
```

### dag.getCommonByPrefix      

- API 说明：通过前缀查询dag数据库的接口
- 函数定义：func GetCommonByPrefix(ctx context.Context, prefix string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getCommonByPrefix",
    "params":[
	     "gp"
	    ],
	    "id":1
}
```
- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"all_items","info":{"msMediatorSchedule":"+HD4bpXhoqePhPyANdwvJf/iQqob9ZUZwQCV0csp4lIkWm3GNPBCq6S8ELhHMQsAlYxefLXlGJ/jEdfmdi8RQuc3dS5+AJUt2lliY1DD7tLtOJF4TbciL4eM9QCVnktMqB3j110kpvfeIdCWZfgPU5UA"},"hex":""}"
}
```

### dag.getTxByHash          

- API 说明：获取某个交易的具体信息
- 函数定义：func GetTxByHash(ctx context.Context, hashHex string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxByHash",
    "params":[
	     "0x41f08a702ad435d56ada0eb768801fa51698708413f4cad7011566d28d047374"
	    ],
	    "id":1
}
```
- 返回值说明
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"transaction_info","info":{"tx_hash":"0xae8ea7e5bf61da3964e634a779dbd1f2e29880fd13b5f9873bcdef864a49ce10","tx_size":230,"payment":[{"inputs":[{"txid":"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f","message_index":0,"out_index":6,"unlock_script":"304402201360c4a6b8324243a35e2fdf72c7e52e4149214ea9aa6af36a32df361d38726902204478835b19a1737ad0c0a18279663cd0d6d09c7db5516538be43ea6be84254c001 021811f05e44b65c4b2c44a6094267025d7fe2fa78cfce8745bc6d3c518a3dcb80","from_address":""}],"outputs":[{"amount":10000,"asset":"PTN","to_address":"P1KRsLzHFTERXB5sUbmD72EturderGFkBo6","lock_script":"OP_DUP OP_HASH160 ca2645d37794e9e2bedbb0c4ae3d5c07980ae804 OP_EQUALVERIFY OP_CHECKSIG"}],"locktime":0,"number":0}],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":null,"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null,"unit_hash":"0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216","unit_height":24719,"timestamp":"2019-07-17T09:24:00+08:00","tx_index":1},"hex":""}"
}
```

### dag.getUnitByHash          

- API 说明：获取某个hash的Unit信息
- 函数定义：func GetUnitByHash(ctx context.Context, condition string) string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUnitByHash",
    "params":[
	     "0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"unit_header":{"parents_hash":["0x9a33e16412aac3c84b6dc65b03ed98ffa82883ae8d45cb92a6e9453e7ed059f7"],"hash":"0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216","mediator_address":"P1Ma3tbdDSdSZRMnQcMUJjnYDiaVeCvdA2p","mediator_pubkey":"02bf90034fc9077a8228e25bdef35327d9bc7241deab3421fc0f782981244886ba","mediator_sign":"304402206ea3447fd154936aaf82f765e350f11f4abbe0e0ffad54db5770eb50ae5e408702202b6348696aa0dd4c74efa74b3f479cc48d3c7eb3345c74368b2f0c79ef8bf6a4","group_sign":"","group_pubKey":"","root":"0x0b9497601cec92eb621963e78ef001e849b0cfcefa4a8c30283439d478842cf6","txs_illegal":[],"index":{"asset_id":"PTN","index":24719},"extra":"","creation_time":"2019-07-17T09:24:00+08:00"},"transactions":[{"tx_hash":"0x9a08d906a25f02fe251c4f36c9aa40e4bc85b0a410d8a138edd5c2fe583a1df0","tx_size":199,"payment":[],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":{"row_number":0,"contract_id":"PCGTta3M4t3yXu8uRgkKvaWd2d8DRUp5qmM","args":[],"read_set":"[{\"key\":\"Addr:P1Ma3tbdDSdSZRMnQcMUJjnYDiaVeCvdA2p\",\"version\":{\"height\":{\"asset_id\":\"PTN\",\"index\":24715},\"tx_index\":0},\"contract_id\":\"\"}]","write_set":"[{\"is_delete\":false,\"key\":\"Addr:P1Ma3tbdDSdSZRMnQcMUJjnYDiaVeCvdA2p\",\"value\":\"100.0005PTN;\"}]","payload":"","error_code":0,"error_message":""},"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null},{"tx_hash":"0xae8ea7e5bf61da3964e634a779dbd1f2e29880fd13b5f9873bcdef864a49ce10","tx_size":230,"payment":[{"inputs":[{"txid":"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f","message_index":0,"out_index":6,"unlock_script":"304402201360c4a6b8324243a35e2fdf72c7e52e4149214ea9aa6af36a32df361d38726902204478835b19a1737ad0c0a18279663cd0d6d09c7db5516538be43ea6be84254c001 021811f05e44b65c4b2c44a6094267025d7fe2fa78cfce8745bc6d3c518a3dcb80","from_address":""}],"outputs":[{"amount":10000,"asset":"PTN","to_address":"P1KRsLzHFTERXB5sUbmD72EturderGFkBo6","lock_script":"OP_DUP OP_HASH160 ca2645d37794e9e2bedbb0c4ae3d5c07980ae804 OP_EQUALVERIFY OP_CHECKSIG"}],"locktime":0,"number":0}],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":null,"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null}],"unit_hash":"0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216","unit_size":683}"
}
```

### dag.getAddrOutpoints       

- API 说明：获取某个地址的所有outpoints信息
- 函数定义：func GetAddrOutpoints(ctx context.Context, addr string) (string, error) 
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getAddrOutpoints",
    "params":[
	     "P1KRsLzHFTERXB5sUbmD72EturderGFkBo6"
	    ],
	"id":1
}
```
- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"address_outpoints","info":[{"txhash":"0xae8ea7e5bf61da3964e634a779dbd1f2e29880fd13b5f9873bcdef864a49ce10","message_index":0,"out_index":0}],"hex":""}"
}
```

### dag.getUnitByNumber        

- API 说明：获取某个高度的unit信息
- 函数定义：func GetUnitByNumber(ctx context.Context, condition string) string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUnitByNumber",
    "params":[
	     "1"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"unit_header":{"parents_hash":["0xedf32d8d77ca93437ed593fafb7d219b48b0673163b50a734ad44988fbe4384d"],"hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","mediator_address":"P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ","mediator_pubkey":"026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1","mediator_sign":"3045022100ad499a73139444d027a3692bcda0fc9b0dc1e266f335ee9a01bc7389176f2cc902201d23a61f97dc73876767dc65db9a441b2a73ee0d17792228ab5e75c58c3062d8","group_sign":"","group_pubKey":"","root":"0x81d8cb5611e3d320873f74cbc85195e49323e9189b4de7716ab8d299a43e4705","txs_illegal":[],"index":{"asset_id":"PTN","index":1},"extra":"","creation_time":"2019-07-01T19:29:14+08:00"},"transactions":[{"tx_hash":"0x0fbf56abd55ba37fc7c0f6659ef8620ab239e711e3dae228045cb70dd4fb3276","tx_size":128,"payment":[],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":{"row_number":0,"contract_id":"PCGTta3M4t3yXu8uRgkKvaWd2d8DRUp5qmM","args":[],"read_set":"[]","write_set":"[{\"is_delete\":false,\"key\":\"Addr:P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ\",\"value\":\"0.00015PTN;\"}]","payload":"","error_code":0,"error_message":""},"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null}],"unit_hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","unit_size":380}"
}
```

### dag.stableUnitNum          

- API 说明：获取当前稳定单元个数
- 函数定义：func StableUnitNum() uint64
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_stableUnitNum",
    "params":[],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": 25017
}
```

### dag.getFastUnitIndex       

- API 说明：获取dag里某条链的最新高度信息
- 函数定义：func GetFastUnitIndex(ctx context.Context, assetid string) string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getFastUnitIndex",
    "params":[
	     "ptn"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{\"fast_hash\":\"0x94b43239f65a8c426c5360d2ea0500500da4fe611f8d9c5cd5aad05e2a271fdf\",\"fast_index\":25061,\"stable_hash\":\"0x94b43239f65a8c426c5360d2ea0500500da4fe611f8d9c5cd5aad05e2a271fdf\",\"stable_index\":25061}"
}
```

### dag.getHeaderByHash        

- API 说明：获取某个hash的header信息
- 函数定义：func GetHeaderByHash(ctx context.Context, condition string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getHeaderByHash",
    "params":[
	     "0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"header","info":{"parents_hash":["0x9a33e16412aac3c84b6dc65b03ed98ffa82883ae8d45cb92a6e9453e7ed059f7"],"hash":"0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216","mediator_address":"P1Ma3tbdDSdSZRMnQcMUJjnYDiaVeCvdA2p","mediator_pubkey":"02bf90034fc9077a8228e25bdef35327d9bc7241deab3421fc0f782981244886ba","mediator_sign":"304402206ea3447fd154936aaf82f765e350f11f4abbe0e0ffad54db5770eb50ae5e408702202b6348696aa0dd4c74efa74b3f479cc48d3c7eb3345c74368b2f0c79ef8bf6a4","group_sign":"","group_pubKey":"","root":"0x0b9497601cec92eb621963e78ef001e849b0cfcefa4a8c30283439d478842cf6","txs_illegal":[],"index":{"asset_id":"PTN","index":24719},"extra":"","creation_time":"2019-07-17T09:24:00+08:00"},"hex":"f8cee1a09a33e16412aac3c84b6dc65b03ed98ffa82883ae8d45cb92a6e9453e7ed059f7f86aa102bf90034fc9077a8228e25bdef35327d9bc7241deab3421fc0f782981244886bab846304402206ea3447fd154936aaf82f765e350f11f4abbe0e0ffad54db5770eb50ae5e408702202b6348696aa0dd4c74efa74b3f479cc48d3c7eb3345c74368b2f0c79ef8bf6a48080a00b9497601cec92eb621963e78ef001e849b0cfcefa4a8c30283439d478842cf6c0d490400082bb08000000000000000000000082608f80845d2e78b080"}"
}
```

### dag.getHeaderByNumber      

- API 说明: 获取某个高度的header信息
- 函数定义: func GetHeaderByNumber(ctx context.Context, condition string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getHeaderByNumber",
    "params":[
	     "1"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"header","info":{"parents_hash":["0xedf32d8d77ca93437ed593fafb7d219b48b0673163b50a734ad44988fbe4384d"],"hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","mediator_address":"P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ","mediator_pubkey":"026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1","mediator_sign":"3045022100ad499a73139444d027a3692bcda0fc9b0dc1e266f335ee9a01bc7389176f2cc902201d23a61f97dc73876767dc65db9a441b2a73ee0d17792228ab5e75c58c3062d8","group_sign":"","group_pubKey":"","root":"0x81d8cb5611e3d320873f74cbc85195e49323e9189b4de7716ab8d299a43e4705","txs_illegal":[],"index":{"asset_id":"PTN","index":1},"extra":"","creation_time":"2019-07-01T19:29:14+08:00"},"hex":"f8cde1a0edf32d8d77ca93437ed593fafb7d219b48b0673163b50a734ad44988fbe4384df86ba1026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1b8473045022100ad499a73139444d027a3692bcda0fc9b0dc1e266f335ee9a01bc7389176f2cc902201d23a61f97dc73876767dc65db9a441b2a73ee0d17792228ab5e75c58c3062d88080a081d8cb5611e3d320873f74cbc85195e49323e9189b4de7716ab8d299a43e4705c0d290400082bb0800000000000000000000000180845d19ee8a80"}"
}
```

### dag.getTxByReqId           

- API 说明：通过reqid获取某个交易
- 函数定义：func GetTxByReqId(reqid string) (*ptnJson.Tx,error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxByReqId",
    "params":[
	     ""
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"transaction_info","info":{"tx_hash":"0xae8ea7e5bf61da3964e634a779dbd1f2e29880fd13b5f9873bcdef864a49ce10","tx_size":230,"payment":[{"inputs":[{"txid":"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f","message_index":0,"out_index":6,"unlock_script":"304402201360c4a6b8324243a35e2fdf72c7e52e4149214ea9aa6af36a32df361d38726902204478835b19a1737ad0c0a18279663cd0d6d09c7db5516538be43ea6be84254c001 021811f05e44b65c4b2c44a6094267025d7fe2fa78cfce8745bc6d3c518a3dcb80","from_address":""}],"outputs":[{"amount":10000,"asset":"PTN","to_address":"P1KRsLzHFTERXB5sUbmD72EturderGFkBo6","lock_script":"OP_DUP OP_HASH160 ca2645d37794e9e2bedbb0c4ae3d5c07980ae804 OP_EQUALVERIFY OP_CHECKSIG"}],"locktime":0,"number":0}],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":null,"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null,"unit_hash":"0x58da6c494ecb3866dbb906ca7b0e63b1c7b6d56348b8646728fa039e8745a216","unit_height":24719,"timestamp":"2019-07-17T09:24:00+08:00","tx_index":1},"hex":""}"
}
```

### dag.getUnitSummaryByNumber 

- API 说明：获取某个高度的unit信息
- 函数定义：func GetUnitSummaryByNumber(ctx context.Context, condition string) string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUnitSummaryByNumber",
    "params":[
	     "1"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"unit_header":{"parents_hash":["0xedf32d8d77ca93437ed593fafb7d219b48b0673163b50a734ad44988fbe4384d"],"hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","mediator_address":"P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ","mediator_pubkey":"026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1","mediator_sign":"3045022100ad499a73139444d027a3692bcda0fc9b0dc1e266f335ee9a01bc7389176f2cc902201d23a61f97dc73876767dc65db9a441b2a73ee0d17792228ab5e75c58c3062d8","group_sign":"","group_pubKey":"","root":"0x81d8cb5611e3d320873f74cbc85195e49323e9189b4de7716ab8d299a43e4705","txs_illegal":[],"index":{"asset_id":"PTN","index":1},"extra":"","creation_time":"2019-07-01T19:29:14+08:00"},"transactions":["0x0fbf56abd55ba37fc7c0f6659ef8620ab239e711e3dae228045cb70dd4fb3276"],"unit_hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","unit_size":380,"transaction_count":1}"
}
```

### dag.headUnitNum            

- API 说明：获取最新单元的高度
- 函数定义：func HeadUnitNum() uint64
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_headUnitNum",
    "params":[],
	"id":1
}
```

- 返回值：
```
{}
```

### dag.headUnitHash          

- API 说明：获取最新单元的hash
- 函数定义: func HeadUnitHash() string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_headUnitHash",
    "params":[],
	"id":1
}
```

- 返回值：
```
{}
```

### dag.headUnitTime           

- API 说明：获取最新单元的时间戳
- 函数定义: func HeadUnitTime() uint64
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_headUnitTime",
    "params":[],
	"id":1
}
```

- 返回值：
```
{}
```

### dag.getAddrUtxos           

- API 说明：获取某个地址的所有utxo
- 函数定义：func GetAddrUtxos(addr string) ([]*ptnjson.UtxoJson, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getAddrUtxos",
    "params":[
	     "P1KRsLzHFTERXB5sUbmD72EturderGFkBo6"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"address_utxos","info":[{"txid":"0xae8ea7e5bf61da3964e634a779dbd1f2e29880fd13b5f9873bcdef864a49ce10","message_index":0,"out_index":0,"amount":10000,"asset":"PTN","pk_script_hex":"0x76a914ca2645d37794e9e2bedbb0c4ae3d5c07980ae80488ac","pk_script_string":"OP_DUP OP_HASH160 ca2645d37794e9e2bedbb0c4ae3d5c07980ae804 OP_EQUALVERIFY OP_CHECKSIG","create_time":"2019-07-17T09:24:00+08:00","lock_time":0,"flag_status":"normal","coin_days":0}],"hex":""}"
}
```

### dag.getTxHashByReqId       

- API 说明：根据reqid获取某个交易的hash
- 函数定义：func GetTxHashByReqId(ctx context.Context, hashHex string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxHashByReqId",
    "params":[
	     "ae8b5d390df6b3e897abad08558049bada9d813e91b0b322d0bd9315fdbfe8a0"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{\"item\":\"tx_hash\",\"info\":\"0xad8afe8428ec90fab37d05e5f0304e8bb2ecf4861a9028122fed153033cfc219\",\"hex\":\"\"}"
}
```

### dag.getTxHashByReqId       

- API 说明：根据reqid获取某个交易
- 函数定义：func GetTxByReqId(ctx context.Context, hashHex string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxByReqId",
    "params":[
	     "ae8b5d390df6b3e897abad08558049bada9d813e91b0b322d0bd9315fdbfe8a0"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"transaction_info","info":{"tx_hash":"0xad8afe8428ec90fab37d05e5f0304e8bb2ecf4861a9028122fed153033cfc219","tx_size":596,"payment":[{"inputs":[{"txid":"0x55d5d13d133755bd4364542a0fb11727d67945d0018fad0f43b5d573eb63696b","message_index":0,"out_index":52,"unlock_script":"304402204249ff5ab39bd22f29f651146751b90c351e856da4345fbfb4283518f279486f0220214dc8e5692278ce3ed95edf2cf9d6570d2464f38cd8b40d016b1cb9393bc79301 021811f05e44b65c4b2c44a6094267025d7fe2fa78cfce8745bc6d3c518a3dcb80","from_address":""}],"outputs":[{"amount":9999999999,"asset":"PTN","to_address":"P1Jku18W4WkymVKMWN5zaWpbcb4kxf6yNvR","lock_script":"OP_DUP OP_HASH160 c2c76f17c63f81ba5adf7c0f15d699d00954f2b8 OP_EQUALVERIFY OP_CHECKSIG"}],"locktime":0,"number":0}],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":{"row_number":2,"contract_id":"PCGTta3M4t3yXu8uRgkKvaWd2d8DSfQdUHf","args":["{\"invoke_address\":\"P1Jku18W4WkymVKMWN5zaWpbcb4kxf6yNvR\",\"invoke_tokens\":null,\"invoke_fees\":{\"amount\":1,\"asset\":\"PTN\"}}","","testAddBalance","jay","100"],"read_set":"[]","write_set":"[{\"is_delete\":false,\"key\":\"jay\",\"value\":\"MTAw\",\"contract_id\":\"\"}]","payload":"100","error_code":0,"error_message":""},"contract_stop":null,"signature":{"row_number":3,"signature_set":["pubkey:02bf90034fc9077a8228e25bdef35327d9bc7241deab3421fc0f782981244886ba,signature:30440220244d501a02d8e385ecac173a3586deaa60f0e808836109067fb09ffff83a799402202ea570f51d9fd7107dd858add75f7fc9e7c76691998756bdc100964544ac3a76"]},"install_request":null,"deploy_request":null,"invoke_request":{"row_number":1,"contract_addr":"PCGTta3M4t3yXu8uRgkKvaWd2d8DSfQdUHf","Args":["testAddBalance","jay","100"],"timeout":0},"stop_request":null,"unit_hash":"0x998e795cc12eec1cc21a835c3843c7db16e09bdf4db96ec5f1765542d455d81b","unit_height":25719,"timestamp":"2019-07-17T10:47:20+08:00","tx_index":1},"hex":""}"
}
```

### dag.getUnitsByIndex        

- API 说明：根据高度区间和token类型获取所有unit信息
- 函数定义：func GetUnitsByIndex(ctx context.Context, start, end decimal.Decimal, asset string) string
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUnitsByIndex",
    "params":[
	     1,1,"ptn"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"units","info":[{"unit_header":{"parents_hash":["0xedf32d8d77ca93437ed593fafb7d219b48b0673163b50a734ad44988fbe4384d"],"hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","mediator_address":"P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ","mediator_pubkey":"026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1","mediator_sign":"3045022100ad499a73139444d027a3692bcda0fc9b0dc1e266f335ee9a01bc7389176f2cc902201d23a61f97dc73876767dc65db9a441b2a73ee0d17792228ab5e75c58c3062d8","group_sign":"","group_pubKey":"","root":"0x81d8cb5611e3d320873f74cbc85195e49323e9189b4de7716ab8d299a43e4705","txs_illegal":[],"index":{"asset_id":"PTN","index":1},"extra":"","creation_time":"2019-07-01T19:29:14+08:00"},"transactions":[{"tx_hash":"0x0fbf56abd55ba37fc7c0f6659ef8620ab239e711e3dae228045cb70dd4fb3276","tx_size":128,"payment":[],"fee":0,"account_state_update":null,"data":[],"contract_tpl":null,"contract_deploy":null,"contract_invoke":{"row_number":0,"contract_id":"PCGTta3M4t3yXu8uRgkKvaWd2d8DRUp5qmM","args":[],"read_set":"[]","write_set":"[{\"is_delete\":false,\"key\":\"Addr:P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ\",\"value\":\"0.00015PTN;\"}]","payload":"","error_code":0,"error_message":""},"contract_stop":null,"signature":null,"install_request":null,"deploy_request":null,"invoke_request":null,"stop_request":null}],"unit_hash":"0xbc605fe09b3f02261d1da5ff36376c84ace1cf4d2f55d8e28640bbb14dbdeb5f","unit_size":380}],"hex":""}"
}
```

### dag.getHexCommon           

- API 说明: 获取某个hex的value
- 函数定义: func GetHexCommon(ctx context.Context, key string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getHexCommon",
    "params":[
	     "versions"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"1.0.0"
}
```

### dag.getTxPoolTxByHash      

- API 说明: 根据hash获取某个txpool tx信息
- 函数定义：func GetTxPoolTxByHash(ctx context.Context, hex string) (string, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxPoolTxByHash",
    "params":[
	 "0x0ee61e8797d24176b9689a6617b5d9f89dfd888c665ee810a63a682d83641bb2"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"txpool_tx","info":{"tx_hash":"0x0ee61e8797d24176b9689a6617b5d9f89dfd888c665ee810a63a682d83641bb2","unit_hash":"","payment":{"inputs":[{"txid":"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f","message_index":0,"out_index":7,"unlock_script":"3045022100ea8cdbe5f20a6fccb6000fe04eb0696e0c7ad445f44db7940d8bb908ab2cd18a02201a46ec5ed73f75f56885649a31fd9421b737d4141e3ab35923867b036329348f01 021811f05e44b65c4b2c44a6094267025d7fe2fa78cfce8745bc6d3c518a3dcb80","from_address":""}],"outputs":[{"amount":10000,"asset":"PTN","to_address":"P1KRsLzHFTERXB5sUbmD72EturderGFkBo6","lock_script":"OP_DUP OP_HASH160 ca2645d37794e9e2bedbb0c4ae3d5c07980ae804 OP_EQUALVERIFY OP_CHECKSIG"}],"locktime":0,"number":0},"tx_messages":"[{\"app\":0,\"payload\":{\"inputs\":[{\"signature_script\":\"SDBFAiEA6ozb5fIKb8y2AA/gTrBpbgx61EX0TbeUDYu5CKss0YoCIBpG7F7XP3X1aIVkmjH9lCG3N9QUHjqzWSOGewNjKTSPASECGBHwXkS2XEssRKYJQmcCXX/i+njPzodFvG08UYo9y4A=\",\"extra\":\"\",\"pre_outpoint\":{\"txhash\":\"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f\",\"message_index\":0,\"out_index\":7}}],\"outputs\":[{\"value\":\"10000\",\"pk_script\":\"dqkUyiZF03eU6eK+27DErj1cB5gK6ASIrA==\",\"asset\":\"PTN\"}],\"lock_time\":0}}]","froms":[{"txhash":"0x575c888b6eb2cea7934b8ff825541e801fa2f9739d22a541882c9812aed5e02f","message_index":0,"out_index":7}],"creation_date":"2019-07-17T11:02:30.3046326+08:00","priority":43290000,"pending":true,"confirmed":false,"is_orphan":false,"index":0,"extra":null},"hex":""}"
}
```

### dag.getUnstableUnits       

- API 说明：获取当前dag里未稳定的单元
- 函数定义：func GetUnstableUnits() []*ptnjson.UnitSummaryJson
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUnstableUnits",
    "params":[
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": [
		{
			"unit_header": {
				"parents_hash": [
					"0x80dbb3c1c124de3e296e9009d9c3ac804a723224665ed029b912c5f1008df3ff"
				],
				"hash": "0x79166b15a43bad15926934a87099de6e15e35b2d58779d12bd0b32ee1e84c153",
				"mediator_address": "P1Ma3tbdDSdSZRMnQcMUJjnYDiaVeCvdA2p",
				"mediator_pubkey": "02bf90034fc9077a8228e25bdef35327d9bc7241deab3421fc0f782981244886ba",
				"mediator_sign": "3045022100e11a9eb9af91222af2481dcb9a5a2e39bb2b266d078d24cda73050e04d6ddc9f0220560cbe85c0fb7c8695e1df7d5e05fa64b9d6b8a91fe153db6666127b4b2b4661",
				"group_sign": "",
				"group_pubKey": "",
				"root": "0x3bb048bf5ca9cad9d025a926b936b8aadbc3a7782d6c084efb316660bd990d5d",
				"txs_illegal": [],
				"index": {
					"asset_id": "PTN",
					"index": 25914
				},
				"extra": "",
				"creation_time": "2019-07-17T11:03:35+08:00"
			},
			"transactions": [
				"0x32710dffa47c4ae9f47451f7b47d3f52cae9fed2a437daec4f222ebc9277ea3d"
			],
			"unit_hash": "0x79166b15a43bad15926934a87099de6e15e35b2d58779d12bd0b32ee1e84c153",
			"unit_size": 340,
			"transaction_count": 1
		},
		{
			"unit_header": {
				"parents_hash": [
					"0x79166b15a43bad15926934a87099de6e15e35b2d58779d12bd0b32ee1e84c153"
				],
				"hash": "0x31989b58f6a7db2e8636c53ca9c1e3a86e6fc25c0013f1046a8527c69270efe1",
				"mediator_address": "P15BSyoGorBA9i5bmQxZSWKw5w7FiDgyVDJ",
				"mediator_pubkey": "026993b69ef315abfaedd2b9b7eec5f309afde2f58c13b8592d204b95b1e2421d1",
				"mediator_sign": "3045022100f4bd5c3f793dfe8a81ec8c7a45248fa261c86cc1f52a33723608958d1a8f6a970220318a4d70e1bbb8596d131f748ddbd5974b08327c4a766b3987318444f64de50d",
				"group_sign": "",
				"group_pubKey": "",
				"root": "0xe03f44cb6951ab937bee84dd2637cabcc68843580acd1e17429fc2b43c790856",
				"txs_illegal": [],
				"index": {
					"asset_id": "PTN",
					"index": 25915
				},
				"extra": "",
				"creation_time": "2019-07-17T11:03:40+08:00"
			},
			"transactions": [
				"0x7cd46ca66a7387bd38a30f5c4bea3362a842e5fc13774ac805da109ace1bf369"
			],
			"unit_hash": "0x31989b58f6a7db2e8636c53ca9c1e3a86e6fc25c0013f1046a8527c69270efe1",
			"unit_size": 340,
			"transaction_count": 1
		}
	]
}
```

### dag.getAllUtxos            

- API 说明: 获取所有未花费的Utxo
- 函数定义: func GetAllUtxos() ([]*ptnjson.UtxoJson, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getAllUtxos",
    "params":[
	    ],
	"id":1
}
```

- 返回值：
```
{
	"all_utxos": {"item":"","info":"",},
}
```

### dag.getTxSearchEntry       

- API 说明 获取某个交易在被打包单元里的索引及单元信息
- 函数定义 func GetTxSearchEntry(hash common.Hash) (*ptnjson.TxSerachEntryJson, error)
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getTxSearchEntry",
    "params":[
	     "0x0ee61e8797d24176b9689a6617b5d9f89dfd888c665ee810a63a682d83641bb2"
	    ],
	"id":1
}
```

- 返回值：
```
{
	"jsonrpc": "2.0",
	"id": 1,
	"result": "{"item":"tx_entry","info":{"unit_hash":"0xb514597142f349c71a5f3c77b760d143bc82fddbb061e62e588b69339b4b0257","asset_id":"","unit_index":25902,"tx_index":1},"hex":""}"
}
```

### dag.getUtxoEntry           

- API 说明: 获取某个utxo
- 函数定义: func GetUtxoEntry()
- 参数说明：
```
{
    "jsonrpc":"2.0",
    "method":"dag_getUtxoEntry",
    "params":[
	         ""
	    ],
	"id":1
}
```

- 返回值：
```
{}
```

---
---

## 5.Mediator rpc接口

---

### mediator.apply                

- API 说明

  普通节点提交相关信息，申请成为mediator节点。

- 函数定义

  ```go
  Apply(args MediatorCreateArgs) (*TxExecuteResult, error)
  ```

- 参数说明

  ```go
  type MediatorCreateArgs struct {
  	*modules.MediatorCreateOperation
  }
  type MediatorCreateOperation struct {
  	*core.MediatorInfoBase
  	*core.MediatorApplyInfo
  }
  type MediatorInfoBase struct {
  	AddStr     string `json:"account"`    // mediator账户地址
  	InitPubKey string `json:"initPubKey"` // mediator的初始群签名公钥
  	Node       string `json:"node"`       // mediator节点信息，包括ip和端口等
  }
  type MediatorApplyInfo struct {
  	ApplyInfo string `json:"applyInfo"` //  申请信息
  }
  ```

- 返回值说明

  ```go
  type TxExecuteResult struct {
  	TxContent string      `json:"txContent"` // 交易内容
  	TxHash    common.Hash `json:"txHash"`    // 交易hash
  	TxSize    string      `json:"txSize"`    // 交易大小
  	TxFee     string      `json:"txFee"`     // 交易费用
  	Tip       string      `json:"tip"`       // 提示
  	Warning   string      `json:"warning"`   // 警告
  }
  ```

---

### mediator.getInfo              

- API 说明

  获取指定mediator的相关信息

- 函数定义

  ```go
  GetInfo(addStr string) (*modules.MediatorInfo, error)
  ```

- 参数说明

  ```go
  addStr string // mediator地址
  ```

- 返回值说明

  ```go
  type MediatorInfo struct {
  	*core.MediatorInfoBase
  	*core.MediatorApplyInfo
  	*core.MediatorInfoExpand
  }
  type MediatorInfoExpand struct {
  	TotalMissed          uint64 `json:"totalMissed"`          // 当前mediator未能按照调度生产区块的总个数
  	LastConfirmedUnitNum uint32 `json:"lastConfirmedUnitNum"` // 当前mediator最新生产的区块编号
  	TotalVotes           uint64 `json:"totalVotes"`           // 当前mediator的总共得票数量
  }
  ```

---

### mediator.lookupMediatorInfo   

- API 说明

  遍历当前链所有mediator的信息

- 函数定义

  ```go
  LookupMediatorInfo() []*modules.MediatorInfo
  ```

- 参数说明

  无

- 返回值说明

  所有mediator的信息列表

---

### mediator.startProduce         

- API 说明

  让mediator节点开始生产区块

- 函数定义

  ```go
  StartProduce() bool
  ```

- 参数说明

  无

- 返回值说明

  true，表示节点之前没有生产区块，现在开始生产区块；

  false，表示节点之前已经在生产区块，现在继续生产区块；

---

### mediator.isActive             

- API 说明

  判断指定地址是否为活跃mediator

- 函数定义

  ```go
  IsActive(addStr string) (bool, error)
  ```

- 参数说明

  ```go
  addStr string // mediator地址
  ```

- 返回值说明

  true 或者 false，或者其他错误信息

---

### mediator.listActives          

- API 说明

  获取所有活跃mediator

- 函数定义

  ```go
  ListActives() []string
  ```

- 参数说明

  无

- 返回值说明

  mediator地址数组列表

---

### mediator.payDeposit           

- API 说明

  申请mediator后，缴纳保证金

- 函数定义

  ```go
  PayDeposit(from string, amount decimal.Decimal) (*TxExecuteResult, error)
  ```

- 参数说明

  ```go
  from string // mediator地址
  amount decimal.Decimal // 缴纳保证金的额度，例如50，单位ptn
  ```

- 返回值说明

  交易的执行结果，或者错误信息

---

### mediator.stopProduce          

- API 说明

  让mediator节点停止生产区块

- 函数定义

  ```go
  StopProduce() bool
  ```

- 参数说明

  无

- 返回值说明

  true，表示节点之前在生产区块，现在停止生产区块

  false，表示节点之前就停止生产区块，现在也不区块

---

### mediator.vote                 

- API 说明

  指定账户给指定若干mediator投票

- 函数定义

  ```go
  Vote(voterStr string, mediatorStrs []string) (*TxExecuteResult, error)
  ```

- 参数说明

  ```go
  voterStr string // 投票账户地址
  mediatorStrs []string // 被投的mediator地址列表
  ```

- 返回值说明

  交易的执行结果，或者错误信息

---

### mediator.dumpInitDKS          

- API 说明

  随机获取一组mediator群签名所需要的初始公私钥

- 函数定义

  ```go
  DumpInitDKS() (res InitDKSResult)
  ```

- 参数说明

  无

- 返回值说明

  ```go
  type InitDKSResult struct {
  	PrivateKey string `json:"private_key"` // 初始群签名私钥
  	PublicKey  string `json:"public_key"`  // 初始群签名公钥
  }
  ```

---

### mediator.getNextUpdateTime    

- API 说明

  获取下一次链维护（包括换届）的时间

- 函数定义

  ```go
  GetNextUpdateTime() string
  ```

- 参数说明

  无

- 返回值说明

  下一次链维护时间

---

### mediator.isApproved           

- API 说明

  申请成为mediator后，获取基金会的批准信息

- 函数定义

  ```go
  IsApproved(addStr string) (string, error)
  ```

- 参数说明

  指定申请mediator的地址

- 返回值说明

  批准信息，以及错误信息

---

### mediator.listAll              

- API 说明

  获取所有mediator的列表

- 函数定义

  ```go
  ListAll() []string
  ```

- 参数说明

  无

- 返回值说明

  所有mediator的地址列表

---

### mediator.getDeposit           

- API 说明

  获取指定mediator的保证金缴纳情况

- 函数定义

  ```go
  GetDeposit(addStr string) (*deposit.MediatorDeposit, error)
  ```

- 参数说明

  ```go
  addStr string // mediator地址
  ```

- 返回值说明

  ```go
  type MediatorDeposit struct {
  	ApplyEnterTime string `json:"apply_enter_time"` // 申请加入时间
  	ApplyQuitTime  string `json:"apply_quit_time"`  // 申请退出时间
  	Status         string `json:"status"`           // 申请状态  申请、同意、退出
  	AgreeTime      string `json:"agree_time"`       // 基金会同意申请时间'
  	DepositBalance
  }
  type DepositBalance struct {
  	Balance   uint64 `json:"balance"`    // 保证金余额
  	EnterTime string `json:"enter_time"` // 交保证金的时间
  	Role      string `json:"role"`       // 角色，包括mediator、jury和developer
  }
  ```

---

### mediator.getVoted             

- API 说明

  获取指定账户投票的mediator地址

- 函数定义

  ```go
  GetVoted(addStr string) ([]string, error)
  ```

- 参数说明

  ```go
  addStr string // 账户地址
  ```

- 返回值说明

  投票的mediator地址列表

---

### mediator.isInList             

- API 说明

  判断指定地址是否是mediator

- 函数定义

  ```go
  IsInList(addStr string) (bool, error)
  ```

- 参数说明

  ```go
  addStr string // 账户地址
  ```

- 返回值说明

  true 或者 false，或者其他错误信息

---

### mediator.listVoteResults      

- API 说明

  获取当前所有mediator投票情况

- 函数定义

  ```go
  ListVoteResults() map[string]uint64
  ```

- 参数说明

  无

- 返回值说明

  每个mediator以及对应的得票数量

---

### mediator.quit                 

- API 说明

  指定mediator申请退出列表

- 函数定义

  ```go
  Quit(medAddStr string) (*TxExecuteResult, error)
  ```

- 参数说明

  ```go
  medAddStr string // mediator地址
  ```

- 返回值说明

  交易执行情况，或者错误信息

---
---

## 6.Wallet rpc接口

### wallet.getAddrTxHistory            

- API 说明:获取地址的交易记录
- 函数定义
(s *PublicWalletAPI)GetAddrTxHistory(ctx context.Context, addr string) ([]*ptnjson.TxHistoryJson, error)
- 参数说明
addr为PTN地址
- 返回值说明
地址交易记录的结构体
- 请求示例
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
### wallet.getFileInfoByFileHash       

- API 说明：根据存证文件哈希查询存证信息

- 函数定义：getFileInfo(filehash string) (string, error)

- 参数说明：文件哈希值（string）

- 返回值说明：

  ```
  unithash 区块哈希值
  unitindex 区块高度
  parentshash 上一个区块哈希值
  transactionhash 交易哈希值
  timestamp 时间戳
  filehash 文件哈希值
  extradata 附加字段
  ```

### wallet.getProofOfExistencesByRef   

- API 说明:根据存证引用标识符查询存证信息

- 函数定义：QueryProofOfExistenceByReference(ref string) ([]*ptnjson.ProofOfExistenceJson, error)

- 参数说明：存证引用标识符（string）

- 返回值说明：  

  ```
  unit_hash  区块哈希值
  tx_id      交易哈希值
  timestamp  时间戳
  main_data  主要存证内容
  extradata  附加字段
  reference  存证的引用标识符
  ```

### wallet.createProofOfExistenceTx    

- API 说明:创建交易构建存证信息
- 函数定义：CreateProofTransaction( params string, password string) (common.Hash, error)
- 参数说明：
{"jsonrpc":"2.0","method":"wallet_createProofOfExistenceTx","params":["P15P5oHLjvoqMHKXjcV2joHYanTnMBDrZzG","存证","附加信息","A","1"],"id":1}

```
P15P5oHLjvoqMHKXjcV2joHYanTnMBDrZzG 交易发起方地址 
存证 存证内容（string）
附加信息 附加字段,随存证内容一同上链（string）
A 存证的引用标识符，可根据此标识查询存证信息（string）
1 区块链标识（固定值）
id：1 区块链内部标记（固定值）
```

- 返回值说明：这笔交易的哈希值(transactionHash)

### wallet.getAddrUtxos                

- API 说明 获取地址所有的UTXO
- 函数定义
GetAddrUtxos(addr common.Address) (map[modules.OutPoint]*modules.Utxo, error)
- 参数说明
将获取UTXO的地址
- 返回值说明
返回值为地址的UTXO
示例：

```
{"jsonrpc":"2.0","method":"wallet_getAddrUtxos","params":["P1Pn45yitddV7qL9EXhPKCkiqkqDjj2mEEn"],"id":1}
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": "{\"item\":\"address_utxos\",\"info\":[{\"txid\":\"0xe4e024bdf9c3c650f6feed3836c8d5e6e48fd5cd196270d7e3b147e2dd329213\",\"message_index\":0,\"out_index\":1,\"amount\":99999989900000000,\"asset\":\"PTN\",\"pk_script_hex\":\"0x76a914f9d80fbaaf56c4fadead8c5ab135600610eb1aae88ac\",\"pk_script_string\":\"OP_DUP OP_HASH160 f9d80fbaaf56c4fadead8c5ab135600610eb1aae OP_EQUALVERIFY OP_CHECKSIG\",\"create_time\":\"2019-05-09T11:00:42+08:00\",\"lock_time\":0,\"flag_status\":\"normal\",\"coin_days\":0,\"amount_with_interest\":99999989900000000}]}"
}
```

### wallet.getFileInfoByTxid           

- API 说明：根据交易哈希值查询存证信息

- 函数定义：getFileInfo(filehash string) (string, error)

- 参数说明：文件哈希值（string）

- 返回值说明：

  ```
  unithash 区块哈希值
  unitindex 区块高度
  parentshash 上一个区块哈希值
  transactionhash 交易哈希值
  timestamp 时间戳
  filehash 文件哈希值
  extradata 附加字段
  ```

### wallet.getPtnTestCoin              

- API 说明
GetPtnTestCoin(ctx context.Context, from string, to string, amount, password string, duration *uint64) (common.Hash, error) 
- 函数定义
从水龙头地址获取测试币
- 参数说明
from:发送测试币的地址
to:接收测试币的地址
amount:发送数量
password:发送地址的私钥解锁密码
duration:地址解锁时间
- 返回值说明
水龙头地址发送测试币后的交易hash值
请求示例
{"jsonrpc":"2.0","method":"wallet_getPtnTestCoin","params":["P15GK12gMx7Ei979MqSjsi7GgZf5Y2dn66e","P1GtaPbhCnSnMHpwEYbHYBVv4wMTz3yMUTG","10","1",10],"id":1}

### wallet.transferPTN                 

- API 说明
从一个地址给另一个地址转帐
- 函数定义
TransferPtn(ctx context.Context, from string, to string,
amount decimal.Decimal, fee decimal.Decimal, Extra string, password string, duration *uint64)
- 参数说明
from:发送测试币的地址
to:接收测试币的地址
amount:发送数量
fee:手续费
Extra:附加信息
password:发送地址的私钥解锁密码
duration:地址解锁时间
- 返回值说明
交易hash值

### wallet.createProofTransaction      

- API 说明：创建交易构建存证信息

- 函数定义：CreateProofTransaction(params string, password string) (common.Hash, error)

- 参数说明：

  ```
  from 交易发起方 （
  proof 上链文件哈希值
  extra 附加字段 随proof一同上链
  fee 交易手续费
  outputs 交易的输出
  address 交易接受方（实际部署后将账户地址告知）
  amount 转账金额
  locktime 锁定脚本时间（固定值）
  id 区块链内部标记（固定值）
  ```

- 返回值说明：这笔交易的哈希值(transactionHash)

### wallet.getAllTokenInfo             

- API 说明
获取所有PRC20和PRC721 token 信息
- 函数定义
GetAllTokenInfo(ctx context.Context) (string, error) 
- 参数说明
无需显式指定
- 返回值说明

所有PRC20和PRC721 token 信息
示例:
"[{\"Symbol\":\"ZXL\",\"TokenType\":1,\"Status\":0,\"CreateAddr\":\"P16ipfCfnsDVsrJwyLLJquy7qyu7qcLzV3U\",\"TotalSupply\":1000,\"SupplyAddr\":\"P16ipfCfnsDVsrJwyLLJquy7qyu7qcLzV3U\",\"AssetID\":\"ZXL+10CZFEK3PL6GZOJJHT\"}]"

### wallet.getOneTokenInfo             

- API 说明
获取某一种PRC20和PRC721 token 信息
- 函数定义
GetOneTokenInfo(ctx context.Context, symbol string) (string, error)
- 参数说明
token 的symbol，即简称
- 返回值说明
该种token的信息

### wallet.getStxo                     

- API 说明
查询已花费UTXO
- 函数定义
GetStxo(ctx context.Context, txid string, msgIdx int, outIdx int) (*ptnjson.StxoJson, error)
- 参数说明
txid:交易hash
msgIdx: message index
outIdx: outindex
- 返回值说明
已花费的StxoJson结构体
'''
type StxoJson struct {
  TxHash         string    `json:"txid"`          // reference Utxo struct key field
  MessageIndex   uint32    `json:"message_index"` // message index in transaction
  OutIndex       uint32    `json:"out_index"`
  Amount         uint64    `json:"amount"`           // 数量
  Asset          string    `json:"asset"`            // 资产类别
  PkScriptHex    string    `json:"pk_script_hex"`    // 要执行的代码段
  PkScriptString string    `json:"pk_script_string"` // 要执行的代码段
  Time           time.Time `json:"create_time"`      //创建该UTXO的时间（打包到Unit的时间）
  LockTime       uint32    `json:"lock_time"`        //锁定时间
  SpentByTxId    string    `json:"spent_by_tx_id"`   //交易hash
  SpentTime      time.Time `json:"spent_time"`       //花费时间
  //CoinDays       uint64    `json:"coin_days"`        //这个Utxo存在多少天了。用于计算利息
  //AmountWithInterest uint64    `json:"amount_with_interest"` //包含利息后的金额
}
'''
### wallet.sendRawTransaction          

- API 说明
广播签名后的交易
- 函数定义
SendRawTransaction(ctx context.Context, params string) (common.Hash, error)
- 参数说明
params:签名并且进行rlp编码后的交易字符串
- 返回值说明
交易hash

### wallet.transferToken               

- API 说明构造并签名广播传输token的交易
- 函数定义
TransferToken(ctx context.Context, asset string, from string, to string,amount decimal.Decimal, fee decimal.Decimal, Extra string, password string, duration *uint64) (common.Hash, error)
- 参数说明
asset:资产类型
from:发送者地址
to:接收者地址
amount:数量
fee:手续费
Extra:附加信息
password:地址解锁密码
duration:解锁时长
- 返回值说明
交易hash

### wallet.createRawTransaction        

- API 说明
创建原始交易
- 函数定义
CreateRawTransaction(ctx context.Context, from string, to string, amount, fee decimal.Decimal) (string, error)
- 参数说明
from:发送地址
to:接收地址
amount:数量
fee:手续费
- 返回值说明
原始交易经过rlp编码后的hex字符串

### wallet.getBalance                  

- API 说明
获取当前地址余额
- 函数定义
GetBalance(ctx context.Context, address string) (map[string]decimal.Decimal, error)
- 参数说明
address:PTN地址
- 返回值说明
资产类型及其余额

### wallet.getProofOfExistencesByAsset 

- API 说明：根据token标识符查询存证信息（tranfertoken调用时添加存证信息）

- 函数定义：QueryProofOfExistenceByAsset(asset string) ([]*ptnjson.ProofOfExistenceJson, error)

- 参数说明：token 标识符（string）

- 返回值说明：

  ```
  unit_hash 区块哈希值
  tx_id 交易哈希值
  timestamp 时间戳
  main_data 主要存证内容
  extradata 附加字段
  reference 存证的引用标识符
  ```

## 7.Contract rpc接口

### contract.ccinstall                     

- API 说明：本地接口测试，完成用户合约模板的本地安装
 
- 函数定义
  Ccinstall(ccname, ccpath, ccversion, ccdescription, ccabi, cclanguage string) (hexutil.Bytes, error)
- 参数说明
  - ccname：模板名称
  - ccpath：模板安装路径
  - ccversion：模板版本号
  - ccdescription：模板描述
  - ccabi：abi描述
  - cclanguage：模板语言类型

- 返回值说明
  - hexutil.Bytes：模板Id
  - error：错误信息

### contract.ccdeploy                      

- API 说明：本地接口测试，完成合约模板的本地部署
- 函数定义
 Ccdeploy(templateId string, param []string) (*ContractDeployRsp, error)
- 参数说明
  - templateId:合约模板Id
  - param：部署合约模板时指定init参数
- 返回值说明
  - ContractDeployRsp：部署合约返回信息，包含了请求Id及合约Id
  - error：错误信息

### contract.ccinvoke                      

- API 说明：本地接口测试，完成合约调用
- 函数定义
  Ccinvoke(contractAddr string, param []string)(string, error)
- 参数说明
  - contractAddr：合约地址
  - param：合约执行参数
- 返回值说明
  - string：合约执行结果
  - error：合约执行错误信息

### contract.ccquery                       

- API 说明：合约执行结果查询
- 函数定义
  Ccquery(contractAddr string, param []string, timeout uint32) (string, error) 
- 参数说明
  - contractAddr：合约地址
  - param：合约查询参数
  - timeout：合约查询超时时间
- 返回值说明
  - string：合约查询结果
  - error：错误信息


### contract.ccinstalltx                   

- API 说明：合约模板安装
- 函数定义
  Ccinstalltx(from, to, daoAmount, daoFee, tplName, path, version, ccdescription, ccabi, cclanguage string, addr []string) (*ContractInstallRsp, error) 
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - tplName：模板名称
  - path：模板文件路径
  - version：模板名称
  - ccdescription：模板描述
  - ccabi：abi描述
  - cclanguage：模板语言类型，默认"go"
  - addr：指定合约部署、执行的节点地址
- 返回值说明
  - ContractInstallRsp：合约安装信息，包括交易请求Id，合约模板Id
  - error：错误信息

### contract.ccdeploytx                    

- API 说明：完成合约模板的部署
- 函数定义
  Ccdeploytx(ctx context.Context, from, to, daoAmount, daoFee, tplId string, param []string, extData string) (*ContractDeployRsp, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - tplId：合约模板Id
  - param：合约部署参数，即合约init的指定参数
  - extData：合约部署扩展数据
- 返回值说明
  - ContractDeployRsp：合约部署信息，包括合约交易请求Id，合约Id
  - error：错误信息

### contract.ccinvoketx                    

- API 说明：合约执行，实现合约的invoke功能
- 函数定义
  Ccinvoketx(from, to, daoAmount, daoFee, deployId string, param []string, certID string, timeout string) (*ContractDeployRsp, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - deployId：合约部署Id，即合约Id
  - param：合约执行参数，即合约invoke对应的参数
  - certID：用户证书ID
  - timeout：合约执行超时时间，设置为0，则默认使用配置文件制定超时时间，单位秒
- 返回值说明
  - ContractDeployRsp：合约执行结果，包括合约交易请求Id，合约Id
  - error：错误信息

### contract.ccinvoketxPass                

- API 说明：合约执行，通过接口指定密码方式解锁账户
- 函数定义
 CcinvoketxPass(from, to, daoAmount, daoFee, deployId string, param []string, password string, duration *uint64, certID string) (string, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - deployId：合约部署Id，即合约Id
  - param：合约执行参数，即合约invoke对应的参数
  - password：账户密码
  - duration：解锁账户有效时间
  - certID：用户证书ID
- 返回值说明
  - string：执行结果信息
  - error：错误信息

### contract.ccinvokeToken                      

- API 说明：完成token合约执行功能
- 函数定义
 CcinvokeToken(from, to, toToken, daoAmount, daoFee, assetToken, amountToken, deployId string, param []string) (*ContractDeployRsp, error) 
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - assetToken：token资产Id
  - amountToken：token金额
  - deployId：部署Id，即合约Id
  - param：合约执行参数，即合约invoke的参数
- 返回值说明
  - ContractDeployRsp：合约执行结果，包括合约交易请求Id，合约Id
  - error：错误信息


### contract.ccstoptx                      

- API 说明：停止用户合约执行
- 函数定义
 Ccstoptx(ctx context.Context, from, to, daoAmount, daoFee, contractId string) (string, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - contractId：合约Id
- 返回值说明
  - string：合约交易请求Id
  - error：错误信息


### contract.depositContractInvoke

- API 说明:保证金合约执行
- 函数定义
  DepositContractInvoke(from, to, daoAmount, daoFee string,
	param []string) (string, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - param：合约执行参数
- 返回值说明
  - string：合约执行结果
  - error：错误信息

### contract.sysConfigContractInvoke

- API 说明：系统配置合约执行
- 函数定义
  SysConfigContractInvoke(from, to, daoAmount, daoFee string, param []string) (string, error)
- 参数说明
  - from：转账发送方地址
  - to：转账接收方地址
  - daoAmount：转账金额，单位道
  - daoFee：本次交易费用，单位道
  - param：合约执行参数
- 返回值说明
  - string：合约执行结果 
  - error：错误信息
  

### contract.depositContractQuery

- API 说明：保证金合约执行结果查询
- 函数定义
  DepositContractQuery(param []string) (string, error)
- 参数说明
  - param：查询参数
- 返回值说明
  - string：查询结果
  - error：错误信息

###  contract.sysConfigContractQuery      

- API 说明：系统配置合约执行结果查询
- 函数定义
 SysConfigContractQuery(param []string) (string, error)
- 参数说明
  - param:查询参数
- 返回值说明
  - string：查询结果
  - error：错误信息


### contract.getAllContractsUsedTemplateId           

- API 说明：查看某个模板id对应着多个合约实例的合约信息
- 函数定义
  GetAllContractsUsedTemplateId(tplId string) ([]*ptnjson.ContractJson, error)
- 参数说明
  - tplId：模板Id
- 返回值说明
  - ptnjson.ContractJson：合约Json信息
  - error：错误信息

### contract.getContractInfoByAddr

- API 说明：通过合约地址，获取合约的详细信息
- 函数定义
  GetContractInfoByAddr(contractAddr string) (*ptnjson.ContractJson, error) 
- 参数说明
  - contractAddr：合约地址
- 返回值说明
  - ptnjson.ContractJson：合约Json格式的详细信息
  - error：错误信息


### contract.getContractInfoById

- API 说明：通过合约Id，获取合约的详细信息
- 函数定义
  GetContractInfoById(contractId string) (*ptnjson.ContractJson, error)
- 参数说明
  - contractId：合约Id 
- 返回值说明
  - ptnjson.ContractJson：合约Json格式的详细信息
  - error：错误信息

### contract.getContractTemplateInfoById

- API 说明：通过合约模板id获取模板信息
- 函数定义
  GetContractTemplateInfoById(contractTplId string) (*modules.ContractTemplate, error)
- 参数说明
  - contractTplId：合约模板Id
- 返回值说明
  - modules.ContractTemplate合约模板详细信息
  - error：错误信息


###  contract.listAllContractTemplates         

- API 说明：获取已经安装过的合约模板信息
- 函数定义
  listAllContractTemplates()([]*ptnjson.ContractTemplateJson, error)
- 参数说明
  
- 返回值说明
  - ptnjson.ContractTemplateJson：合约模板Json信息
  - error：错误信息


### contract.listAllContracts

- API 说明：获取部署的所有合约信息
- 函数定义
  listAllContracts() ([]*ptnjson.ContractJson, error)
- 参数说明
  
- 返回值说明
  - ptnjson.ContractJson：合约Json格式信息
  - error：错误信息


## 8.Debug rpc接口

### debug.backtraceAt                 

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.gcStats                     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.memStats                    

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.seedHash                    

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.stopGoTrace                 

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.blockProfile                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.getAllTokenBalance          

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.metrics                     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.setBlockProfileRate         

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.storageRangeAt              

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.verbosity                   

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.ccinvoke                    

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.getBadBlocks                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.mutexProfile                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.setGCPercent                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.vmodule                     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.chaindbCompact              

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.getBlockRlp                 

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.preimage                    

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.setHead                     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.writeBlockProfile           

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.chaindbProperty             

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.getModifiedAccountsByHash   

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.printBlock                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.setMutexProfileRate         

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.traceBlock                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.writeMemProfile             

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.getModifiedAccountsByNumber 

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.stacks                      

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.traceBlockByHash            

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.writeMutexProfile           

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.cpuProfile                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.goTrace                     

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.queryDbByKey                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.startCPUProfile             

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.traceBlockByNumber          

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.dumpBlock                   

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.queryDbByPrefix             

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.startGoTrace                

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.traceBlockFromFile          

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.freeOSMemory                

- API 说明
- 函数定义
- 参数说明
- 返回值说明


### debug.saveCommon                  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.stopCPUProfile              

- API 说明
- 函数定义
- 参数说明
- 返回值说明

### debug.traceTransaction  

- API 说明
- 函数定义
- 参数说明
- 返回值说明

## 9.txpool rpc接口

### txpool.content 

- API 说明: 获取交易池所有的交易列表
- 函数定义: func Content() map[string]map[string]*RPCTransaction
- 参数说明：
  - 无
- 返回值说明：
  - pending：已打包的RPCTransaction的json详细信息
  - queued: 未打包的PCTransaction的json详细信息

### txpool.queue

- API 说明：获取交易池中未打包交易列表
- 函数定义：func Queue() map[common.Hash]*modules.Transaction
- 参数说明：
  - 无
- 返回值说明：
  - hash为key的map列表，内容是交易的详细信息


### txpool.pending 

- API 说明: 获取交易池已打包的未确认交易列表
- 函数定义：func Pending() ([]*ptnjson.TxPoolPendingJson, error)
- 参数说明：
  - 无
- 返回值说明：
  - txpoolPendingJson的列表信息
  - error 错误信息

### txpool.status

- API 说明: 获取交易池中的交易信息
- 函数定义  func Status() map[string]hexutil.Uint
- 参数说明：
  - 无
- 返回值说明：
  - pending：已经打包的交易数
  - queue：未打包的交易数
  - orphan：孤儿交易数

