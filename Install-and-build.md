Install Go
The build process for gptn requires Go 1.10.

You'll need to add Go's bin directories to your $PATH environment variable e.g., by adding these lines to your /etc/profile (for a system-wide installation) or $HOME/.profile:
```
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:$GOPATH/bin
```
(If you run into trouble, see the Go install instructions).

Download and Compile GPTN
```
$ go get -u -d github.com/palletone/go-palletone

$ go get -u -d github.com/palletone/adaptor

$ go get -u -d github.com/palletone/eth-adaptor

$ go get -u -d github.com/palletone/btc-adaptor

$ cd $GOPATH/src/github.com/palletone/go-palletone

$ make clean;make gptn
```