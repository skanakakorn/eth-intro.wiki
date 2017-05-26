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