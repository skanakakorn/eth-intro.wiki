### Creating a new account

Creates a new account and prints the address.
On the console, use:

```
> personal.newAccount("password1")

> personal.newAccount()
Passphrase: 
Repeat passphrase: 
"0x257918acc909e5eaf049fe4eb6aff9d6d3529b1f"
```

You have now created 2 accounts.

From shell prompt, use:
```
geth account new
```

### Listing your accounts

```
> personal.listAccounts
> eth.accounts
["0xb662c5bebd681fb6e297153b05bfd4330d193429", "0xdf1865f76485cf468449dce2754fd9335053c274", "0x257918acc909e5eaf049fe4eb6aff9d6d3529b1f"]
```
### Sending Ether

From geth console
```javascript
personal.unlockAccount(eth.accounts[0],"", 6000)
sender = eth.accounts[0];
receiver = eth.accounts[1];
amount = web3.toWei(0.0001, "ether")
tx = eth.sendTransaction({from:sender, to:receiver, value: amount})
```

You can look at the transaction detail like this:
```
> eth.getTransaction(tx)
or
> eth.getBlock("pending", true).transactions
or
> eth.pendingTransactions
or
> eth.getBlock(BLOCK_NUMBER)
```

This output indicates that there is one transaction pending.
```
[{
    blockHash: "0xb036f95c268223255d5c60b440de20c365c3fcc07fea5de187f88aea67e3fde6",
    blockNumber: 17,
    from: "0xb662c5bebd681fb6e297153b05bfd4330d193429",
    gas: 90000,
    gasPrice: 20000000000,
    hash: "0xebdd63695acd7be2a92cd3748480d9af55cc3bbe5b433e96f96c472391550045",
    input: "0x",
    nonce: 1,
    to: "0xdf1865f76485cf468449dce2754fd9335053c274",
    transactionIndex: 0,
    value: 100000000000000
}]
```

If your transaction is pending forever, why ?

If you running your nodes on testnet check your transaction, balances, block,
and etc.  https://ropsten.etherscan.io

Getting account balances. Try this one line at at time.
```javascript
eth.getBalance(eth.accounts[1])
web3.fromWei(eth.getBalance(eth.accounts[1]))
for (e in eth.accounts) { console.log(eth.getBalance(eth.accounts[e])) };
loadScript('gethutil.js')
checkAllBalances()
```
Sending ether via javascript. Make sure you modify your port in send_ether.js
properly.
```
$ nodejs send_ether.js --to ADDRESS
```

Geth can execute java script directly.
```
$ geth --exec 'loadScript("checkbalances.js")' attach http://localhost:8545
```

There is a script mine_background.js which does automatic mining. You would not need this in the latest version of geth with --dev option.
We can use --preload option to load this script when connecting as client.
```
$ geth --preload mine_background.js attach http://localhost:8545
```

Tips:
Start 3 ssh windows (using putty for Windows), one would run server with console.
One would start as client and preload mine_background.js. One would start as regular client.

Exercise: 
1. Use --preload option to make checkAllBalances available in your console.
2. Using pico to edit send_ether.js to add option --amount so you can specify the amount of to 
send to an address. You can use ctrl-x y to save the file.