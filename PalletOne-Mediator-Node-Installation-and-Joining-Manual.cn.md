本文档演示在 PalletOne 区块链中，如何成为 Mediator 超级节点，大概需要如下3步：

1. 准备 Mediator 超级节点所需要的硬件配置；
2. 准备 Mediator 超级节点所需要的软件环境；
3. 成为 PalletOne 的 Mediator 超级节点；

### 1. 硬件配置要求
PalletOne基金会推荐 Mediator 超级节点的配置如下：

- CPU： 4vCPU
- 内存：16GB
- 硬盘：500GB
- 网络带宽：10M
- 操作系统：Linux x64系统，推荐用Ubuntu16.04或者CentOS7.2，及以上
云主机、虚拟服务器或者物理服务器皆可。

**注：** 前期由于链上Dapp少，可降低配置，至少需要以下的硬件配置要求：

- CPU： 2vCPU
- 内存：8GB
- 硬盘：200GB
- 网络带宽：5M

云主机推荐

- 阿里云：https://www.aliyun.com/product/ecs
- 腾讯云：https://cloud.tencent.com/product/cvm
- AWS：https://aws.amazon.com/cn/ec2

### 2.软件环境准备

#### 2.1安装Docker

以 ubuntu16.04 server 为例，参考： https://docs.docker.com/install/linux/docker-ce/ubuntu/

执行以下命令：

```bash
(1) apt-get update
(2) apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
(3) curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
(4) apt-key fingerprint 0EBFCD88
(5) add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
(6) apt-get update
```

(7)查看版本： apt-cache madison docker-ce

```bash
$ apt-cache madison docker-ce

  docker-ce | 5:18.09.1~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 5:18.09.0~3-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.1~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  docker-ce | 18.06.0~ce~3-0~ubuntu       | https://download.docker.com/linux/ubuntu  xenial/stable amd64 Packages
  ...
```

安装18.03.1~ce~3-0~ubuntu版本

```bash
(8)apt-get install docker-ce=18.03.1~ce~3-0~ubuntu containerd.io

(9)如果不是root权限，则需要将应用用户加入docker组

    9.1  创建docker用户组

    sudo groupadd docker

    9.2  应用用户加入docker用户组

    sudo usermod -aG docker ${USER}

    9.3  重启docker服务

    sudo systemctl restart docker

    9.4  切换或者退出当前账户再从新登入

    su root              //切换到root用户
    su ${USER}     //再切换到原来的应用用户以上配置才生效
```

(10)验证docker安装是否完成。

```bash
docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
1b930d010525: Pull complete 
Digest: sha256:92695bc579f31df7a63da6922075d0666e565ceccad16b59c3374d2cf4e8e50e
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
1. The Docker client contacted the Docker daemon.
2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
(amd64)
3. The Docker daemon created a new container from that image which runs the
executable that produces the output you are currently reading.
4. The Docker daemon streamed that output to the Docker client, which sent it
to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
$ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
https://hub.docker.com/

For more examples and ideas, visit:
https://docs.docker.com/get-started/
```

(11)查看docker版本

```bash
docker version

Client:
Version: 18.03.1-ce
API version: 1.37
Go version: go1.9.5
Git commit: 9ee9f40
Built: Wed Jun 20 21:43:51 2018
OS/Arch: linux/amd64
Experimental: false
Orchestrator: swarm

Server:
Engine:
Version: 18.03.1-ce
API version: 1.37 (minimum version 1.12)
Go version: go1.9.5
Git commit: 9ee9f40
Built: Wed Jun 20 21:42:00 2018
OS/Arch: linux/amd64
Experimental: false
```

#### 2.2NTP时间同步

```bash
(1)在安装ntpd之前，我们应该关闭timesyncd：

>sudo timedatectl set-ntp no

(2)验证timesyncd是否关闭：

>timedatectl

Network time on: no输出。 这意味着timesyncd已经停止。

(3)安装ntp

sudo apt-get install ntp
(4)启动ntpd服务。

service ntp start
```

(5) ntpq -p进行验证。
![在这里插入图片描述](https://img-blog.csdnimg.cn/2019121607595973.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2dncTg5,size_16,color_FFFFFF,t_70)
参考：https://www.howtoing.com/how-to-set-up-time-synchronization-on-ubuntu-16-04/

### 3 成为 Mediator 节点
1. 下载解压gptn
依据不同系统下载最新的release版本：https://github.com/palletone/go-palletone/releases

2. 加入PalletOne网络, 并同步数据
执行启动程序gptn：

     ```bash
    $ cd mainnet
    $ nohup ./gptn &
     ```

    此时已加入palletone网络，并且正在同步历史数据；

3. 创建帐户及获取PTN代币
可运行如下子命令创建账户：

```bash
& ./gptn account new
```

可通过他人转移，或者交易所交易获得，目前PTN支持的交易所，可在如下网站上查询：
https://www.feixiaohao.com/currencies/palletone/

5. 成为 Mediator
关于如何成为mediator，请参考： https://github.com/palletone/go-palletone/wiki/Howto-Become-a-Mediator.cn

6. Mediator 生产单元
关于如何让一个 Mediator 生产单元，请参考：https://github.com/palletone/go-palletone/wiki/Howto-Run-a-Unit-producing-Mediator.cn
