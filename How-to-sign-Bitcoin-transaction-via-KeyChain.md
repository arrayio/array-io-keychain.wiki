
Here you can find an instruction on how to sign a Bitcoin transaction with KeyChain.

### 1. Download and install KeyChain for [macOS](https://github.com/arrayio/array-io-keychain/releases/download/0.21/KeyChain.Installer.zip) 

### 2. Select a key

Start with the command `wscat -c ws://localhost:16384/, then select a key.

```javascript
{ 
  "command": "select_key"
}
```

### 3. 

### 4. Transfer money to the address corresponding to the public key

In case you work with testnet - 
https://coinfaucet.eu/en/btc-testnet/

### 5. Check the balance on the address - it should have enough BTC for a successful transfer.



### 6. Sign transaction with the key that you have generated

You can find an example of the code [here](https://gist.github.com/dtaipov/819befc211f12c572783fbfeb2911768)


### 7. Check Insight

