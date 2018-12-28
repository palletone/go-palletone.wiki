1.Install and build
```
$ cd $GOPATH/src/github.com/palletone/go-palletone

$ make clean;make gptn
```
2.Install dependencies
```
$ sudo apt-get install jq

$ sudo apt-get install tcl tk expect
```
3.Create private chain
```
$ mv $GOPATH/src/github.com/palletone/go-palletone/cmd/deployment ~/.

$ cd ~/deployment

$ ./deploy.sh
```
Note:Prompt input the numbers of mediator nodes you want.The numbers of nodes must odd number.
```
$ cd node1

$ ./gptn
```
Note:Order to start the gptn.The first mediator node EnableStaleProduction=true in ptn-config.toml
```
$ ./gptn attach palletone/gptn.ipc
```

