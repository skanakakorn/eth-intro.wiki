## Your first contract

### Writing your first contract
```
pragma solidity ^0.4.10;
contract MessageStorage {
    string storedData;

    event Set(
        address indexed _from,
        string s
    );

    function set(string s) {
        storedData = s;
        Set(msg.sender, s);
    }

    function get() constant returns (string retVal) {
        return storedData;
    }
}
```

This is stored in a file called contract_1st.sol.

### Compiling your first contract.

You can compile contract via various means. The two simplest one are using Remix IDE from Mist and online compiler.

For Mist, select Develop, Open Remix IDE.
For online compiler, open up a browser tab.

https://ethereum.github.io/browser-solidity/#version=soljson-v0.4.10+commit.f0d539ae.js
Copy the contract code to the window of compiler.

Bring up a file create_contract1.js, replace some code with code from “Web3
deploy”.

Execute the contract creation script.
```
$ nodejs create_contract1.js
```

Notice the contract address ? You’ll need it. Save it somewhere.

Verify that contract has been created.
On test net, goto http://testnet.etherscan.io

### Interacting with your 1st contract

Let’s copy and paste this to geth console line by line so we can interact with
the contract more.
```javascript
accounts = web3.eth.accounts;
// unlock from_account 600 secs
web3.personal.unlockAccount(accounts[0],"password1",6000)
from_account = accounts[0];
```

Replace the contract address with the one you created. If you don't replace,
you will end up using my contract.

```javascript
contract_address = "0xa957F6211F48baD6ACdFb5aCC68E1F98A8596303"
```

Replace this abi with the correct abi from the “Interface” output of online
compiler.
```javascript
abi = [{"constant":false,"inputs":[{"name":"s","type":"string"}],"name":"set","outputs":[],"type":"function"},{"constant":true,"inputs":[],"name":"get","outputs":[{"name":"retVal","type":"string"}],"type":"function"},{"anonymous":false,"inputs":[{"indexed":true,"name":"_from","type":"address"},{"indexed":false,"name":"s","type":"string"}],"name":"Set","type":"event"}]
```

Try chainging message from "Nick One" to something else.
```javascript
contract = web3.eth.contract(abi).at(contract_address)
msg = "Nick One"
tx_hash = contract.set.sendTransaction(msg,{from: from_account})
```

Check if your message is correct.
```javascript
tx_data = web3.eth.getTransaction(tx_hash)
console.log(contract.get())
```

All of the codes for interacting with contract are in the file
call_contract.js.

### Questions
* What is ABI ?
* Why does a contract have an address ?
* Using `eth.getTransactionCount` and `eth.getTransactionFromBlock` how
 do you figure out which block has a transaction ?
* Using `eth.getTransactionReceipt TRANSACTION_HASH` print a transaction receipt.
* Write a Contract called "Math" that has function multiply. The function would look like this
```
    function multiply(int a, int b) constant returns(int retVal) {
        return a * b;
    }
```
* From "Math" contract, add a function called `setBase(int baseVal)`. This would 
set multiplication base. Add another function called mulbase(int param). This would multiply 
param with baseVal and return int. I.E, setBase(3) follow by mulbase(7) would return 21.