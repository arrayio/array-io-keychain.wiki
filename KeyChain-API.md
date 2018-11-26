# Introduction

**KeyChain** is a standalone app for signing transactions and generating key pairs. It stores private keys in an isolated environment with three-layer security protection making it extremely difficult for loggers, debuggers or spyware to intercept them.
**KeyChain** supports transactions from/to various blockchains, including Ethereum and Ethereum classic, Litecoin, Bitcoin, and Bitshares. 

You can integrate **KeyChain** into your project as a service through ```pipe``` or ```websocket```. For quick step-by-step guides see [Pipe integration guide](#pipe-integration-guide) and [WebSocket integration guide](#websocket-integration-guide). For simple installation tutorials for Windows, MacOs, and Linux go to [Installation guides](#installation-guides). 
Getting started

Download KeyChain and follow the [installation guides](#installation-guides) for Linux, MacOs, and Windows.

Windows and MacOs provide graphic installers.

For Linux installation, follow the steps:

1. There is an official KeyChain repository that is protected with the key. To download and install KeyChain, first you need to get the key
```
$ wget -q -O - https://array.io/keychain/keychain_signing_key.pub | Sudo apt-key add -
``` 
2. Install KeyChain from our repository and install it
```
$ sudo sh -c 'echo "deb http://array.io/keychain/deb/ stable main" >> /etc/apt/sources.list.d/array.list'
$ sudo apt-get update
$ sudo apt-get install keychain

Protocol
--------------------------------------------------------------------------------------------------------------------------------
#### Generate a key pair
 
###### JSON request
```javascript
{
  "command": "create",
  "params":
   {
      "keyname": "my_key",
      "encrypted": true,
      "curve": "secp256k1",
      "cipher": "aes256"
  }
}
```
###### Command
create
###### Query parameters
**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
encrypted|```string```|Requests encryption of the key|```true```
curve|```string```|Keychain uses elliptic curve algorithm|```secp256k1```
keyname|```string```|Create a name for your key. This will be a mnemonic label of the key - not the actual key|```my_key```
cipher|```string```|Specifies encryption type (we use ```aes```) and the size of the key in bits|```aes256``` 

###### Response example

```javascript
{"id":0,"result":"my_key@f9a1554e3f5e30c8"}
```

#### Sign transaction in hex format
**NB:** You can sign transactions in hex or hash format.
###### JSON Request
```javascript
{
  "command": "sign_hex",
  "params":
  {
    "chainid": "de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1",
    "transaction": "871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000",
    "blockchain_type": "array",
    "keyname": "my_key"
  }
}
```
###### Command
sign_hex
###### Query parameters
**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
chainid|```string```|Optional parameter for Array and Bitshares-like blockchains. Chainid is the hash of a genesis file used to identify the chain.|```de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1```
transaction|```string```|Hex representation of the transaction|```871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000```
blockchain_type|```string```|Inserts the name of blockchain you’re using. Possible options: Array, Bitcoin, Ethereum, Bitshares.|```array```
keyname|```string```|Inserts the mnemonic label of your key|```my_key``` 

###### Response example
```javascript
{"id":0,"result":"6cc47faa3778d15efeb470cd4154fdceb80633beaed15f0816d93951ffd7629a5fae3fe83c030f5f8a0cea82c1907f85418b93e820ea3b043c116053afae20a300"}
```
###### Error example
```javascript
{"id":0,"error":"Error: keyfile could not found by keyname"}
```
```javascript
{"id":0,"error":"4 parse_error_exception: Parse Error\nExpected '\"' but read '�'\n    {\"char\":\"�\"}\n    json.cpp:98 stringFromStream\nwhile parsing token ''\n    {\"token\":\"\"}\n    json.cpp:122 stringFromStream\nError parsing object\n    {}\n    json.cpp:217 objectFromStream\n\n    {\"str\":\"{\\n  \\\"command\\\": \\\"sign_hex\\\",\\n  \\\"params\\\":\\n  {\\n    \\\"chainid\\\": \\\"de5f4d8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1\\\",\\n    \\\"transaction\\\": \\\"871689d060721b5cec5a010080841e00000000000011130065cd1d0000000000000000\\\",\\n    \\\"blockchain_type\\\": \\\"array\\\",\\n    \\\"keyname\\\": \\\"my swap online key@e755d5b98b6ed747\\\"\\n  }\\n�}\"}\n    json.cpp:479 from_string"}
{"id":0,"error":"Parse Error"}
```

#### Sign transaction in hash format
###### JSON Request
```javascript
{
  "command": "sign_hash",
  "params":
  {
    "sign_type": "VRS_canonical",//default RSV_noncanonical
    "hash": "fe5e4a8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1",
    "keyname": "my_key"
  }
}
```
###### Command
sign_hash
###### Query parameters
**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
sign-type |```string```|Customizes the way secp256 library is used by choosing one of its arguments through sign-type parameter. It has two possible value options: RSV_noncanonical and VRS_canonical. Default value is RSV_noncanonical. Prefix RSV/VRS means signature struct: [R, S, v] or [v, R, S].|```VRS_canonical```
hash |```string```|Hash calculated from the transaction. It can be the result of the first calculation or the second - depending on the type of the blockchain. For example, Bitcoin uses two calculations: to sign a bitcoin transaction you need to transmit the final (second) hash. Ethereum and Array make only one calculation to get the hash.|```fe5e4a8974715e20f47c8bb609547c9e66b0b9e31d521199b3d8d6af6da74cb1```keyname|```string```|Inserts the mnemonic label of your key|```my_key``` 
###### Response example
```javascript
{"id":0,"result":"62826b9c7b6bbfcd89456c1e8068e141d6a46b2c1c0166ed25ba8ad6ede320f4454ff116d13f4e679e8224fcca49f49d50c279ed88513a1db7185946e26811ab01"}
```
```javascript
{"id":0,"error":"Error: keyfile could not found by keyname"}
```
#### List all transactions in JSON format
###### JSON Request
```javascript
{
  "command": "list"
}
```
###### Command
list
###### Query parameters
-

###### Response example
```javascript
{"id":0,"result":["my_key@47f926e22f376478","my_key@e67871253c263de0","my_key@e755d5b98b6ed747","my_key@f9a1554e3f5e30c8"]}
```
#### Delete a key 
###### JSON Request
```javascript
{ 
  "command": "remove",
  "params": 
  {
    "keyname": "my_key"
  }
}
```
###### Command
remove
###### Query parameters
**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
keyname|```string```|Inserts the name of the key you want to delete|```my_key``` 
###### Response example
```javascript
{"id":0,"result":true}
```
#### Calculate public key from private key
###### JSON Request
```javascript
{ 
  "command": "public_key",
  "kind": "bitshares", // optional
  "params": 
  {
    "keyname": "my_key"
  }
}
```
###### Command
public_key
###### Query parameters
**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
keyname|```string```|Inserts the name of the key from which you want to calculate|```my_key```

###### Response example
```javascript
{"id":0,"result":"a7aea4bd112706655cb7014282d2a54658924e69c68f5a54f2cd5f35c6fcba9b610d6ae8549f960ae96e23ffc017f305c1d8664978c8ba8a1cc656fd9d068ef5"}
```
#### Lock all unlocked keys 
This command protects you from any hostile intervention into the KeyChain while you have left your computer without supervision.

###### JSON Request
```javascript
{
  "command": "lock"
}
```
###### Command
lock
###### Query parameters
-
###### Response example
```javascript
{"id":0,"result":true}
```
#### Unlock private key
Unlock your key when you are ready to use it. It will stay active for a certain time which you can specify under ‘set_unlock_time’ command (see below). The active mode set by ‘set_unlock_time’ command allows to make transactions without entering a passphrase.
**NB:** ‘Sign_hex’ and ‘sign_hash’ commands assume implicit unlocking of your keys. 
###### JSON Request
```javascript
{
  "command": "unlock"
  "params":
  {
    "keyname": "my_key@be5f6e75878b84ba"
  }
}
```
###### Command

unlock 

###### Query parameters

**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
keyname|```string```|Inserts the name of the key from which you want to calculate|```my_key```

###### Response example

```javascript
{"id":0,"result":true}
```

#### Set active timeout 

The keys are locked by default. However, you can unlock them for a particular time. This time can be specified under ‘set_unlock_command’.
```javascript
{
  "command": "set_unlock_time"
  "params":
  {
    "seconds": "300"
  }
}
```

###### Command

set_unlock_time

###### Query parameters

**Parameter**|**Type**|**Description**|**Value example**
---|---|---|---
seconds|```integer```|Specifies the time of active key mode in seconds|```300```

###### Response example
```javascript
{"id":0,"result":true}
```

## Integration guides

#### Pipe integration guide

Open stream input to start sending JSON requests through STDIN - STDOUT pipes.
 
Here you will find an example of KeyChain integration using Node.js
[need Node.js request stdin]

For descriptions of all the commands and parameters, see Protocol.

#### WebSocket integration guide
##### JavaScript integration
Install KeyChain → 

To start integrating KeyChain through WebSocket, you will need to install KeyChain from our source [INSERT LINK]. For more detailed instructions , go to Installation guides. 


After installing KeyChain you will need to create a web page that connects to WebSocket.

Below is an example of how to write a simple HTML page in JavaScript. 
[Write our own example in JS]
```javascript
<!DOCTYPE html>
<html>
  <head>
    <title>websocketd count example</title>
    <style>
      #count {
        font: bold 150px arial;
        margin: auto;
        padding: 10px;
        text-align: center;
      }
    </style>
  </head>
  <body>
    
    <div id="count"></div>
    
    <script>
      var ws = new WebSocket('ws://localhost:8080/');
      ws.onopen = function() {
        document.body.style.backgroundColor = '#cfc';
      };
      ws.onclose = function() {
        document.body.style.backgroundColor = null;
      };
      ws.onmessage = function(event) {
        document.getElementById('count').textContent = event.data;
      };
    </script>
    
  </body>
</html>
```

Open this page through localhost:
http://localhost:8080/count.html

##### Python integration 

###### Requirements

Python ≥ 3.6

**NB:** This documentation is written for Python ≥ 3.6.

###### 1. Install websocket with: 

Pip install websockets

###### Response example 

`Successfully installed websockets-7.0`

2. 



#### Installation guides

*Download KeyChain and run the graphic installer for Windows or MacOs. For Linux, run the commands that you find in the Linux installation guide after downloading the KeyChain package.*
###### Linux

1. There is an official KeyChain repository that is protected with the key. To download and install KeyChain, first you need to get the key
```
$ wget -q -O - https://array.io/keychain/keychain_signing_key.pub | Sudo apt-key add -
``` 
2. Install KeyChain from our repository and install it
```
$ sudo sh -c 'echo "deb http://array.io/keychain/deb/ stable main" >> /etc/apt/sources.list.d/array.list'
$ sudo apt-get update
$ sudo apt-get install keychain
``` 

###### MacOs

Follow the steps of the graphic installer. All you will need to do is choose a folder and wait until the KeyChain is successfully installed.

[add images to Github and link here]

###### Windows
Run the installer and follow the steps. 
[The work is in progress]
[need screenshots of the installer]


After successful installation you will be returned to the web page or app you started from. The WebSocket server will be ready to work.




