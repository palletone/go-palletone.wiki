本文档演示，如何让一个活跃mediator生产单元，大概需要如下2步：

1. 成为活跃mediator；
2. 修改配置文件，重启gptn；

**注：** 保证本节点为全节点运行。

### 1. 成为活跃mediator

关于如何成为活跃Mediator，请参考 [链接](https://github.com/palletone/go-palletone/wiki/Howto-become-an-active-mediator.cn)

完成以上步骤之后，可在console中，通过如下命令查看自己是否在活跃mediator列表中：

```bash
> mediator.getActives()
```

### 2. 生产单元

编辑 `gptn` 程序对应的 `ptn-config.toml` 文件，找到 `MediatorPlugin.Mediators` ， 在后面追加如下配置：

```bash
[[MediatorPlugin.Mediators]]
Address = "P1xxxx" # mediator账户地址
Password = "password" # mediator账户密码
InitPrivKey = "3u5iudJqaz4dSaKNiANT8U44fheksubQvaQ8BzhWTke4" # mediator群签名初始私钥
InitPubKey = "ageMx8CsPfRdU8LoSnh6DTaQ123tfYJ73VB3UQWZbyG3SGbQTeCrbBWxjd3y9cW9SnF15xNDdDmheftoE9D2iM2yBFr43m84AeQzCbiyN45JGGveUprHEUBWbLGFK1sVf8w3mGKktJgwboatjScPdqBGqGpHg9RjZkPE7GT87j9Zge6"  # mediator群签名初始公钥
```

并修改如下配置：

```bash
[MediatorPlugin]
EnableProducing = true
EnableStaleProduction = false
EnableConsecutiveProduction = false
RequiredParticipation = 0
EnableGroupSigning = false
```

保存以上配置，然后重启gptn程序；

可在console中通过如下命令，查看mediator的相关信息：

```bash
> mediator.getInfo("P1xxx")
```

可在gptn程序的输出日志中，查看mediator的单元生产信息：

```bash
Generated unit 6bxxdd…04xxb6 #1234 @2018-12-29 16:37:30 signed by P1xxxx
```
