本文档演示在palletone测试链中，如何从一个普通账户成为活跃mediator，大概需要如下3步：

1. 创建一个账户，以及准备足够的测试币；
2. 创建一个mediator对象；
3. 投票上一步创建的mediator；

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

在console中创建账户：

```bash
> personal.newAccount()
```

并向管理员领取测试币

### 3. 创建mediator




