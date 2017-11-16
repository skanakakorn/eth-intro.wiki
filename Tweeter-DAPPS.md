Here we are going to implement tweeter using Ethereum contract and nodejs.
[Tweeter Contract](https://github.com/skanakakorn/eth-intro/blob/master/tweet_storage.sol)
The file is named tweet_storage.sol.

The nodejs command line app is here.
[Tweet Node JS Simple App](https://github.com/skanakakorn/eth-intro/blob/master/tweet.js)
The file is named tweet.js.

By default tweet.js will send tweet from account 0.
```
nodejs tweet.js "My tw1"
```

You can use option `--from_index` to send tweet from account 1 instead.
```
nodejs tweet.js --from_index 1 "My tw2"
```

Exercise: tweet.js does not work right away. There are minor things to change to make it work! 
Please look at the source code and try to figure it out.

Use tweet_read.js to read from blockchain for your tweets.
```
nodejs tweet_read.js
nodejs tweet_read.js --latest
```

Exercise: Expand tweet_read.js to use --id option to print any tweet specified by ID.
```
nodejs tweet_read.js --id 0
nodejs tweet_read.js --id 1
```

The solutions for both tweet.js and tweet_read.js are here: https://github.com/skanakakorn/eth-intro/blob/master/ans


Now we want to associate sender's address with some name. Therefor we need name registration system.
Please take a look at [name registry contract name_registry.sol](https://github.com/skanakakorn/eth-intro/blob/master/name_registry.sol).
There is no name registration app. You can write one as an optional work or just use Mist
to fill in the registration data.

Experiment:
1. Register at least 3 names.
2. Try to unregister 2 names. How do you execute contract ?
(Hint) Who is the sender of the transaction ?
3. Use adminUnregister to unregister someone. Execute contract
as admin and not admin.

With name registration we need new contract [tweet_storage2.sol](https://github.com/skanakakorn/eth-intro/blob/master/tweet_storage2.sol) and nodejs dapp tweet2.js 
and tweet_read2.js. These are all in the repositories. Please deploy tweet_storage2.sol.
You need to modify only contract address in tweet2.js and tweet_read2.js for your application
to work.

Here is output from tweet_read2.js
```
Mac[738]:~/w/eth/eth-intro% node tweet_read2.js --latest
{ _: [], latest: true }
Using account: 0xff357062b1345367dc602a1877d9fad79ba6fbfb
Number of tweets:4
Latest tweet:wawa,4,0xff357062b1345367dc602a1877d9fad79ba6fbfb
Name:Jack, address:0xff357062b1345367dc602a1877d9fad79ba6fbfb, msg:wawa
```

Optional work: Implement --id option for tweet_read2.js

Optional work: Modify TweetStorage.sol to allow admin to be different from contract creator.

Optional work: Modify TweetStorage.sol to allow admin to ban only one address from tweeting.
Hint: msg.sender is the one call tweet function.

Optional work: Inspect your code to make sure only admin would have privileges to ban or change admin.

Optional work: Modify TweetStorage.sol to allow admin to ban certain address from using the contract.
Hint: Use mapping(address => bool) _ban_address