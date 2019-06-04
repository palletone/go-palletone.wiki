本文档演示，如何让一个 mediator 生产单元，大概需要如下3步：

1. 成为 mediator；
2. 修改配置文件，重启gptn；
3. 投票成为活跃 mediator；

**注：** 保证本节点为全节点运行。

### 1. 成为 mediator

关于如何成为 Mediator，请参考 [链接](https://github.com/palletone/go-palletone/wiki/Howto-become-a-mediator.cn)

完成以上步骤之后，可在console中，通过如下命令查看自己是否在 mediator 列表中：

```bash
> mediator.isInList("P1xxxx")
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

### 3. 投票为活跃mediator

在console中，可通过如下命令设置自己投票的mediator（多个，可以自己给自己投票）, **也可以拉票，让其他节点给本节点投票** ：

```bash
> mediator.vote("P1xxxx", ["P1xxxx","P1xxxx"])
```

**提示：** 以上命令说明：
* 第1个参数是账户地址（也可以是mediator）；
* 第2个参数是mediator地址；

可通过如下命令，查看指定账户已经给哪些mediator投票：

```bash
> mediator.getVoted("P1xxxx")
```

### 4. 查看是否成为活跃 Mediator

可通过如下命令，下一次mediator投票统计的时间：

```bash
> mediator.getNextUpdateTime()
```

一旦过了统计时间，只要mediator的得票数量，排在前n位，就能成为活跃mediator。

可在console中，通过如下命令查看自己是否在活跃mediator列表中：

```bash
> mediator.listActives
```

或者，直接查看本mediator是否活跃：

```bash
> mediator.isActive("P1xxx")
```

### 5. 查看节点是否生产单元

可在console中通过如下命令，查看mediator的相关信息：

```bash
> mediator.getInfo("P1xxx")
```

查看 mediator 的 lastConfirmedUnitNum 编号是否更新；

可在gptn程序的输出日志中，查看mediator的单元生产信息：

```bash
Generated unit 6bxxdd…04xxb6 #1234 @2018-12-29 16:37:30 signed by P1xxxx
```
