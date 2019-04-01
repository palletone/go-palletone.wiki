本文档演示在palletone测试链中，如何从一个普通账户成为活跃mediator，大概需要如下3步：

1. 创建一个账户，以及准备足够的测试币；
2. 创建一个mediator对象；
3. 投票上一步创建的mediator；
4. 设置期望的活跃mediator数量；

### 1. 环境准备

编译好gptn，并启动：

```bash
$ cd ptn-work

$ ./gptn
```

连接上 console 命令行钱包：

```bash
$ ./gptn attach
```

### 2. 账户和测试币

* 在console中创建账户：

```bash
> personal.newAccount()
```

请牢记自己账户的密码，并保存好keystore。

* 向管理员领取测试币：[Getting PTNs from PalletOne's Testnet Faucet](https://github.com/palletone/go-palletone/wiki/Getting-PTNs-from-PalletOne's-Testnet-Faucet)

### 3. 创建mediator

* 准备好mediator群签名所需要的初始公私钥， 在console中：

```bash
> mediator.dumpInitDKS()
```

请牢记以上公私钥，以备后用。

* 接下来获取mediator节点的node信息，可在console通过如下命令获取：

```bash
> admin.nodeInfo.pnode
```

修改其中的ip地址为外网ip。

最后，创建mediator对象， 在console中：

```bash
> mediator.create({account:"P1xxxx", initPubKey:"xxxxx", node:"pnode://xxxxx", url:"xxx.com"})
```

**提示：** 以上命令说明：
* account：是准备成为mediator的账户地址；
* initPubKey： mediator的群签名所需要的初始公钥；
* node: mediator的节点的node信息，用于mediator节点互连
* url： 当前mediator节点的宣传网站；

可在console，通过如下命令查看是否在mediator列表中（及mediator创建是否完成）：

```bash
> mediator.list
```

在console中，通过如下命令查看mediator的详细信息：

```bash
> mediator.getInfo("P1xxxx")
```

### 4. 投票为活跃mediator

在console中，给mediator投票的（可以自己给自己投票）：

```bash
> mediator.vote("P1xxxx", "P1xxxx")
```

**提示：** 以上命令说明：
* 第1个参数是账户地址（也可以是mediator）；
* 第2个参数是mediator地址；

可通过如下命令，查看指定账户已经给哪些mediator投票：

```bash
> mediator.getVoted("P1xxxx")
```

### 5. 设置期望的活跃mediator数量

在console中，账户设置期望的活跃mediator数量：

```bash
> mediator.setDesiredCount("P1xxxx", 5)
```

**提示：** 以上命令说明：
* 第1个参数是账户地址（也可以是mediator）；
* 第2个参数是期望的活跃mediator数量；

可通过如下命令，查看指定账户已经设置的期望活跃mediator数量：

```bash
> mediator.getDesiredCount("P1xxxx")
```

### 6. 查看是否成为活跃Mediator

可通过如下命令，下一次mediator投票统计的时间：

```bash
> mediator.getNextUpdateTime()
```

一旦过了统计时间，只要mediator的得票数量，排在前n位，就能成为活跃mediator。

可在console中，通过如下命令查看自己是否在活跃mediator列表中：

```bash
> mediator.getActives()
```

