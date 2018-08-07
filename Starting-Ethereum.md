Copyright by Suttipong Kanakakorn 2017.

Please ask permission to distribute this document by sending email to this
address bbdada@gmail.com.

### Starting Ethereum Using Public Test Network
Starting Ethereum node and connect to public test network
```
cd eth-intro
./ge.sh console
```

Exit from console and shutdown the node.
```
>exit
```

If you need log information, start with:
```
./ge.sh --verbosity 5 console 2>>/tmp/eth.log
```

Mute your log, start with:
```
./ge.sh console 2>/dev/null
```
Or
```
geth --verbosity 0 console
```

### Starting ethereum node in development mode
```
/usr/bin/geth --dev \
--datadir "$HOME/myetherdata/devdata" \
--rpc --rpcaddr "0.0.0.0" \
--rpcport 8545 --rpcapi "admin,db,eth,debug,miner,net,shh,txpool,personal,web3" console
```
You can use shell script.
```
./ge_linux_dev.sh
./ge_linux_dev.sh console
```

### Using Ethereum wallet with existing node

Choose one of this command depends on your platform.
```
/Applications/Ethereum\ Wallet.app/Contents/MacOS/Ethereum\ Wallet --rpc http://192.168.56.102:8545
```

### Using Mist with existing node
Choose one of this command depends on your platform.
```
mist.exe --rpc http://192.168.56.102:8545 --swarmurl null

/Applications/Mist.app/Contents/MacOS/Mist --rpc http://192.168.56.102:8545 --swarmurl null

mist --rpc http://192.168.56.102:8545 --swarmurl null
```

### Connect geth as client to a node.
Connect to the local node. Do this on a separate ssh prompt.
```
geth attach http://localhost:8545
geth attach ipc://$HOME/myetherdata/devdata/geth.ipc
```

Link: https://github.com/ethereum/go-ethereum/wiki/JavaScript-Console

Questions:
Try these commands.
```
geth attach
geth attach http://localhost:8500
```

* 1 Why did they fail ?
* 2 What should I do to connect via http to work if I want to use port 8500 ?
* 3 What's the difference between "geth" and "geth attach" ?
* 4 How do you prevent client using http to create an account ?
* 5 How do you limit client to connect to a node only on local machine ?
* 6 How do you use $geth attach ipc://<THE REST> to connect to server using IPC.