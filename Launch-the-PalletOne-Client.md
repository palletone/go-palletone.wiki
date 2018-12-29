1.Install and build

$ cd $GOPATH/src/github.com/palletone/go-palletone

$ make clean;make gptn

2.Download the genesis data

$ wget https://github.com/palletone/go-palletone/releases/download/0.6bat/go-palletone_testnet_v0.6_linux-amd64.tar.gz

$ tar xzvf go-palletone_testnet_v0.6_linux-amd64.tar.gz

$ cd testnet

$ gptn dumpconfig

$ ./gptn --datadir ./palletone --testnet

