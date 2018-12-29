### 1 .Install and build

```bash
$ cd $GOPATH/src/github.com/palletone/go-palletone

$ make clean;make gptn
```

### 2.Install dependencies

```bash
$ sudo apt-get install jq

$ sudo apt-get install tcl tk expect
```

### 3.Create private chain

```bash
$ mv $GOPATH/src/github.com/palletone/go-palletone/cmd/deployment ~/.

$ cd ~/deployment

$ ./deploy.sh
```

**Note:** Prompt input the numbers of mediator nodes you want. The numbers of nodes must odd number.

```bash
$ cd node1

$ ./gptn
```

**Note:** In order to start the gptn chain. The first mediator node `EnableStaleProduction=true` in _ptn-config.toml_

```bash
$ ./gptn attach palletone/gptn.ipc
```

