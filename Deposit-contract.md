## 保证金合约：
Mediator 、 Jury 及 Contract Developer 候选人池的保证金通过 PalletOne 保证金合约执行运作。保证金合约不同于普通的智能合约，该合约固化在 PalletOne 内核中，由 Mediator 执行，具有保证金交付、保证金退还、保证金没收等功能。为了避免 PalletOne 的 Mediator 、 Jury 及 Contract Developer 作恶，有意愿成为 Mediator 、 Jury 及 Contract Developer 的用户必须先交付一定数量的 PalletOne Token 作为运作保证金，以示严肃对待担任 Mediator 、 Jury 及 Contract Developer 角色，从而进入 Mediator 、 Jury 及 Contract Developer 的候选人池。
## 使用手册：

首先启动 ./gptn 程序，通过命令 ./gptn attach 进入 console 客户端。

### Mediator:
想要加入 Mediator 候选人池子，首先需要提交申请，需要基金会来审核通过。
接口调用：
* 申请调用：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","10","10",["ApplyBecomeMediator","{\"key\",\"value\"}"])

说明：前四个参数，主要是构造一笔手续费，**注意**：第四个参数是交易费用，最后中括号才是调用保证金合约的具体函数，第五个参数是函数名称；第六个参是JSON字符串（接受客户端提交的申请的具体内容）。
* 查询申请列表：
>ptn.depositContractQuery(["GetBecomeMediatorApplyList"])

说明：查询保证金合约申请成为 Mediator 的列表，参数是函数名称。
* 基金会处理申请：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForApplyBecomeMediator","ok","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，HandleForApplyBecomeMediator：函数名称；ok:审核行为（ok 同意 或者 no 不同意），同意则加入同意列表，否则直接移除申请列表；P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE：某申请成为 Mediator 的节点地址。
* 查询同意列表：
>ptn.depositContractQuery(["GetAgreeForBecomeMediatorList"])

说明：查询保证金合约已同意成为 Mediator 的列表，参数是函数名称。
* Mediator 交付保证金：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM","2300","10",["MediatorPayToDepositContract"])

说明：**注意**：这里是调用交付保证金功能函数，第一个参数为已经加入 Mediator 同意列表的节点地址，第二个参数为保证金合约地址，第三个参数为交付保证金的金额（额度在配置文件配置，暂时为2000ptn，额度够了，则加入候选列表，不够则不执行；注意：第一次规定 mediator 交付保证要足够，加入候选列表后，可再次增加余额），第四个参数为交易费用，第五个参数是函数名称。
* 查询某地址的账户信息：
>ptn.depositContractQuery(["GetBalanceWithAddr","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE"])

说明：查询保证金合约的某个账户的全部信息，第一个参数是函数名称，第二个参数是某个账户地址。
* 查询 Mediator 候选人池列表：
>ptn.depositContractQuery(["GetListForMediatorCandidate"])

说明：查询保证金合约 Mediator 候选人池的列表，参数是函数名称。
* 申请提取保证金：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","10","10",["MediatorApplyCashback","100"])

说明：第一个参数是申请节点地址，第四个参数是交易费用，第五个参数是函数名称，第六个参数是申请保证金金额，对于mediator，规定退还后的余额需要在保证金规定额度之上，否则申请不执行；即可申请一部分，或者申请退出全部余额
* 查询提取保证金列表：
>ptn.depositContractQuery(["GetListForCashbackApplication"])

说明：查询提取保证金的列表，参数是函数名称。
* 基金会处理退款请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForMediatorApplyCashback","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545723715","ok"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是：某申请提取保证金的节点地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个参数是处理行为（ok 同意或者 no 不同意），同意对账本更新，不同意则移除提取申请列表。
* 基金会或者社区申请没收某个节点：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["ApplyForForfeitureDeposit","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","970","Mediator"])

说明：第一个参数是基金会地址或者社区公认地址；第四个参数是交易费用；第五个是函数名称；第六个是没收某个节点地址；第七个是没收金额；第八个是没收节点角色（Mediator or Jury or Developer）。
* 查询没收申请列表：
>ptn.depositContractQuery(["GetListForForfeitureApplication"])

说明：查询没收申请列表，参数是函数名称。
* 基金会处理没收请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForForfeitureApplication","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545721503","ok"])
说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是被没收地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个是处理行为（ok 同意或者 no 不同意），同意对账本没收更新，不同意则移除没收申请列表。
* Mediator 申请退出候选列表，即退出节点：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","10","10",["MediatorApplyQuitMediator"])

说明：第一个参数是申请节点地址，第四个参数是交易费用，第五个参数是函数名称，**注意**：申请退出的前提是该节点已经交付保证金且已在候选列表当中。
* 查询 Mediator申请退出列表：
>ptn.depositContractQuery(["GetQuitMediatorApplyList"])

说明：查询没收申请退出列表，参数是函数名称。
* 基金会处理 Mediator 退出请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForApplyQuitMediator","no","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是处理行为（ok 同意或者 no 不同意），不同意，则移除出退出申请列表；同意，则移除出退出申请列表，移除出候选列表，删除该节点信息；第七个参数是申请退出 Mediator 候选列表的节点地址。


### Jury:
* Jury 交付保证金：
>ptn.depositContractInvoke("P1LeyLG17YeeXqWUMjkSwsZYRqv37P4farb","PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM","300","10",["JuryPayToDepositContract"])

说明：第一个参数是交付地址；第二个参数是保证金合约地址；第三个参数是交付金额；第四个参数是交易费用；第五个参数是函数名称；**注意**：（额度在配置文件配置，暂时为1000ptn），额度够了，则加入候选列表，不够则不加人候选列表。
* 查询 Jury 候选列表：
>ptn.depositContractQuery(["GetListForJuryCandidate"])
说明：查询 Jury 候选列表，参数是函数名称。
* 查询某地址的账户信息：
>ptn.depositContractQuery(["GetBalanceWithAddr","P1LeyLG17YeeXqWUMjkSwsZYRqv37P4farb"])
说明：查询保证金合约的某个账户的全部信息，第一个参数是函数名称，第二个参数是某个账户地址。
* 申请提取保证金：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","10","10",["JuryApplyCashback","100"])

说明：第一个参数是申请节点地址，第四个参数是交易费用，第五个参数是函数名称，第六个参数是申请保证金金额，对于 Jury ，只要它不在担任陪审团职位且超过交付保证金抵押日期，即可提取保证金。
* 查询提取保证金列表：
>ptn.depositContractQuery(["GetListForCashbackApplication"])

说明：查询提取保证金的列表，参数是函数名称。
* 基金会处理退款请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForJuryApplyCashback","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545723715","ok"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是：某申请提取保证金的节点地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个参数是处理行为（ok 同意或者 no 不同意），同意对账本更新，不同意则移除提取申请列表。
* 基金会或者社区申请没收某个节点：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["ApplyForForfeitureDeposit","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","970","Jury"])

说明：第一个参数是基金会地址或者社区公认地址；第四个参数是交易费用；第五个是函数名称；第六个是没收某个节点地址；第七个是没收金额；第八个是没收节点角色（Mediator or Jury or Developer）。
* 查询没收申请列表：
>ptn.depositContractQuery(["GetListForForfeitureApplication"])

说明：查询没收申请列表，参数是函数名称。
* 基金会处理没收请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForForfeitureApplication","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545721503","ok"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是被没收地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个是处理行为（ok 同意或者 no 不同意），同意对账本没收更新，不同意则移除没收申请列表。

### Developer:
* Developer 交付保证金：
>ptn.depositContractInvoke("P1LeyLG17YeeXqWUMjkSwsZYRqv37P4farb","PCGTta3M4t3yXu8uRgkKvaWd2d8DR32W9vM","300","10",["DeveloperPayToDepositContract"])

说明：第一个参数是交付地址；第二个参数是保证金合约地址；第三个参数是交付金额；第四个参数是交易费用；第五个参数是函数名称；**注意**：（额度在配置文件配置，暂时为1000ptn），额度够了，则加入候选列表，不够则不加人候选列表。
* 查询 Developer 候选列表：
>ptn.depositContractQuery(["GetListForDeveloperCandidate"])
说明：查询 Developer 候选列表，参数是函数名称。
* 查询某地址的账户信息：
>ptn.depositContractQuery(["GetBalanceWithAddr","P1LeyLG17YeeXqWUMjkSwsZYRqv37P4farb"])
说明：查询保证金合约的某个账户的全部信息，第一个参数是函数名称，第二个参数是某个账户地址。
* 申请提取保证金：
>ptn.depositContractInvoke("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","10","10",["DeveloperApplyCashback","100"])

说明：第一个参数是申请节点地址，第四个参数是交易费用，第五个参数是函数名称，第六个参数是申请保证金金额，对于 Developer ，只要它不在担任陪审团职位且超过交付保证金抵押日期，即可提取保证金。
* 查询提取保证金列表：
>ptn.depositContractQuery(["GetListForCashbackApplication"])

说明：查询提取保证金的列表，参数是函数名称。
* 基金会处理退款请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForDeveloperApplyCashback","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545723715","ok"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是：某申请提取保证金的节点地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个参数是处理行为（ok 同意或者 no 不同意），同意对账本更新，不同意则移除提取申请列表。
* 基金会或者社区申请没收某个节点：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["ApplyForForfeitureDeposit","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","970","Developer"])

说明：第一个参数是基金会地址或者社区公认地址；第四个参数是交易费用；第五个是函数名称；第六个是没收某个节点地址；第七个是没收金额；第八个是没收节点角色（Mediator or Developer or Developer）。
* 查询没收申请列表：
>ptn.depositContractQuery(["GetListForForfeitureApplication"])

说明：查询没收申请列表，参数是函数名称。
* 基金会处理没收请求：
>ptn.depositContractInvoke("P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","P1AV1nRL1yy9GpVbyiZnN4mUawhMmqYwiSc","10","10",["HandleForForfeitureApplication","P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1545721503","ok"])

说明：前四个参数，主要是构造一笔手续费，**注意**：此时，第一个参数必须是规定的基金会所持有的地址，第四个参数为交易费用，第五个参数是函数名称；第六个参数是被没收地址；第七个参数是该地址申请时的时间戳（可查询列表查看）；第八个是处理行为（ok 同意或者 no 不同意），同意对账本没收更新，不同意则移除没收申请列表。

### 附加信息：
解锁某个地址：
>personal.unlockAccount("P1CdRTvwTcjmibrTwwM7J6ZnjFPcUqct3yE","1",0)

说明：第一个参数是解锁地址；第二个参数是改地址密码；第三个参数是解锁时间（0 为永久解锁）