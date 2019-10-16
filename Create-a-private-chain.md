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
$ cd $GOPATH/src/github.com/palletone/go-palletone/cmd/deployment ~/.

$ ./deploy.sh
```

**Note:** Prompt input the numbers of mediator nodes you want. The numbers of nodes must odd number.

### 4.launch private chain

```bash
$ ./start.sh
```

**Note:** Prompt input the numbers of mediator nodes you want to launch. This number is greater than or equal to the number of mediators.

```bash
$ cd node1
$ ./gptn attach
```

in the console, start to produce unit:

```bash
> mediator.startProduce()
```
