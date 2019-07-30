## 用户生成证书流程

### 1.安装CA

```shell
$ go get -u github.com/hyperledger/fabric-ca/cmd/...
$ cd $GOPATH/src/github.com/hyperledger/fabric-ca/
$ make fabric-ca-server
$ export PATH=$GOPATH/src/github.com/hyperledger/fabric-ca/bin:$PATH
```

### 2.配置CA

```shell
$ cd ~
$ mkdir cawork
$ cd cawork
$ mkdir root immediateca
$ cd root
# 初始化根CA
$ fabric-ca-server init -b admin:pass
# 修改配置文件 fabric-ca-server-config.yaml
...
affiliations:
   gptn:
      - mediator1
      - mediator2
...
# 启动CA
$ fabric-ca-server start -b admin:pass


# 进入immediateca
$ cd ~/cawork/immediateca
# 初始化immediateca
$ fabric-ca-server init -b admin:pass
# 修改配置文件fabric-ca-server-config.yaml
...
affiliations:
   gptn:
      - mediator1
      - mediator2
 ...
 operations:
    # host and port for the operations server 
    listenAddress: 127.0.0.1:9453   # 如果CA和immediateca在同一台服务器需要修改该端口
 ...
# 启动immediateca，  -u是CA服务器的url信息。
$ fabric-ca-server start -b admin:pass -p 7064 -u http://admin:pass@localhost:7054
```

### 3.配置并启动gptn

- 下载palletone源码<https://github.com/palletone/go-palletone>及相关依赖项目

- 替换gptn核心算法为P256算法

  ```shell
  $ cd go-palletone/common/crypto
  $ vi crypto.go
  ### 将 41 行代码 var MyCryptoLib ICrypto = &CryptoS256{} 替换成 
  ### var MyCryptoLib ICrypto = &CryptoP256{} 
  ```
- 配置$GOPATH/src/github.com/palletone/digital-identity/caconfig.yaml文件
- 编译代码 <https://github.com/palletone/go-palletone/blob/master/README.md>

- 启动gptn前需要初始化根CA证书

  ```shell
  $ gptn newgenesis 
  $ vi ptn-genesis.json 
  ### 将 rootCABytes 替换成  ~/cawork/root/ca-cert.pem 注意每行字节后添加\n字符
  $ gptn init 
  $ nohup gptn &
  ```

### 4.添加中间证书

- ptn-genesis.json中获取根CA地址 rootCAHolder    eg: P1AqKPs9eEzDoPwSjsop6EsoAt2X2NcP3NA
- gptn attach 进入console 

```shell
> personal.unlockAccount("P1AqKPs9eEzDoPwSjsop6EsoAt2X2NcP3NA","1",600000000)
### 注册新地址为中间CA
> personal.newAccount()
### eg: P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ 需要持有PTN
> contract.ccinvoketx("P1AqKPs9eEzDoPwSjsop6EsoAt2X2NcP3NA","P1AqKPs9eEzDoPwSjsop6EsoAt2X2NcP3NA","100","1","PCGTta3M4t3yXu8uRgkKvaWd2d8DRv2vsEk",["addServerCert", "P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ", "-----BEGIN CERTIFICATE-----\nMIICKjCCAdCgAwIBAgIUKFz42qe6wilRQUdZAY+0sMUKD28wCgYIKoZIzj0EAwIw\naDELMAkGA1UEBhMCVVMxFzAVBgNVBAgTDk5vcnRoIENhcm9saW5hMRQwEgYDVQQK\nEwtIeXBlcmxlZGdlcjEPMA0GA1UECxMGRmFicmljMRkwFwYDVQQDExBmYWJyaWMt\nY2Etc2VydmVyMB4XDTE5MDQwMzAyMDEwMFoXDTI0MDQwMTAyMDYwMFowWjELMAkG\nA1UEBhMCVVMxFzAVBgNVBAgTDk5vcnRoIENhcm9saW5hMRQwEgYDVQQKEwtIeXBl\ncmxlZGdlcjEPMA0GA1UECxMGY2xpZW50MQswCQYDVQQDEwJsazBZMBMGByqGSM49\nAgEGCCqGSM49AwEHA0IABMynzrSd0p6BaqAfA900Dzy29qEXtaH2AJMzufopqnUS\n9/7nrV5junl/yLZxYXuqDZUWYcR2rdBrI7S/xy7QzyWjZjBkMA4GA1UdDwEB/wQE\nAwIBBjASBgNVHRMBAf8ECDAGAQH/AgEAMB0GA1UdDgQWBBSSzJORBFrHXZxuEZW+\n8h6wLKZrhjAfBgNVHSMEGDAWgBTX1afYj5nilgp6DMI+J9+l6pU4UDAKBggqhkjO\nPQQDAgNIADBFAiEAzQtkiDaLb5JXNyqCVQRDa8OqTlqSlqoaR0Iecnt9UdACIBjt\nFYc1QxwjJ31OjQTL6JgvFavBgFBRtoRu7rpEYeGy\n-----END CERTIFICATE-----"])

### 查看是否添加成功
> contract.ccquery("PCGTta3M4t3yXu8uRgkKvaWd2d8DRv2vsEk", ["getHolderCertIDs", "P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ"])
```

### 5.用户注册证书

- 用户注册证书需要提供地址和密码，以及注册证书的相关信息 

```shell
### 解锁CA地址
> personal.unlockAccount("P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ","1",600000000) 
### GenCert参数
### P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ  CA地址
### P1BGTtiE1qvbW1NpvjxW2GPnqEkjj1y2ZV  用户地址
### 1  密码   lk  名字    palletone  信息   user 角色   gptn.mediator1  分发证书组织 
> wallet.genCert("P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ","P1BGTtiE1qvbW1NpvjxW2GPnqEkjj1y2ZV","1","lk","palletone","user","gptn.mediator1")
### 查看是否添加成功
> contract.ccquery("PCGTta3M4t3yXu8uRgkKvaWd2d8DRv2vsEk", ["getHolderCertIDs", "P1BGTtiE1qvbW1NpvjxW2GPnqEkjj1y2ZV"])
```

### 6.吊销证书

- 管理员吊销证书，需要ca关联地址的密码和吊销用户地址

```shell
### 解锁CA地址
> personal.unlockAccount("P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ","1",600000000) 
### RevokeCert参数
### P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ  CA地址
### 1  密码  
### P1BGTtiE1qvbW1NpvjxW2GPnqEkjj1y2ZV  用户地址
> wallet.revokeCert("P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ","1","P1BGTtiE1qvbW1NpvjxW2GPnqEkjj1y2ZV")
### 查看是否注销成功
> contract.ccquery("PCGTta3M4t3yXu8uRgkKvaWd2d8DRv2vsEk", ["getCRL", "P15dtShJp7FpdgxCqT6RwZGKdfSSdkRk7GQ"])
```

