
Here you can find an instruction on how to sign an Ethereum transaction with KeyChain.

### Demo page

[Here](https://arrayio.github.io/array-io-keychain/eth_signer/) you can try out signing Ethereum transactions with KeyChain.

### 1. Download and install KeyChain for [macOS](https://github.com/arrayio/array-io-keychain/releases/download/0.11/KeyChain.Installer.v0.11.zip) or [Windows](https://github.com/arrayio/array-io-keychain/releases/download/0.13/keychain.msi)

### 2. Generate the key 

Start with the command `wscat -c ws://localhost:16384/`
and send the `create` command to generate the key

```javascript
{
  "command": "create",
  "params":
   {
      "keyname": "my key",
      "encrypted": true,
      "curve": "secp256k1",
      "cipher": "aes256"
  }
}
```
You will get an **extended name** of the key which consists of the name you have given it as a prefix and the first 8 bytes of the hash. Note that from now on you should insert the extended key! 

### NB: 

**Insert your own extended name of the key!** Do not copy the following code together with the key name that we use because it is specified here only as an example of how your key name might look like. **Use your own key name!**

Then request a public key via

```javascript
{ 
  "command": "public_key",
  "params": 
  {
    "keyname": "my key@f9a1554e3f5e30c8"
  }
}
```

### 3. Calculate the address from the publicKey

```javascript
const ethUtil = require('ethereumjs-util');
const publicKey = 'YOUR_PUBLIC_KEY';
const fromAdd = ethUtil.publicToAddress(publicKey).toString('hex');
```

### 4. Transfer money to the address corresponding to the public key

In case you work with ropsten - 
https://faucet.ropsten.be/

### 5. Check the balance on the address - it should have enough ether for a successful transfer.

```javascript
web3.eth.getBalance(fromAdd) 
.then(console.log);

```

### 6. Sign transaction with the key that you have generated

You can find an example of the code [here](https://gist.github.com/cypherpunk99/3e1314f8cc62cd675fa5c8f7bbe97923)

### 7. [Check Etherscan](https://ropsten.etherscan.io/address/0x1ba05dad1abe91fdea3afffe9676b59076ce0ece)

![screen shot 2018-11-30 at 19 19 52](https://user-images.githubusercontent.com/34011337/49658738-d35b3680-fa53-11e8-9d49-7739492ecab7.png)