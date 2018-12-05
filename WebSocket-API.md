**KeyChain** contains a WebSocket API. This API can be used to stream information from a KeyChain instance to any client that implements WebSockets. Implementations in different languages:

- NodeJS
- Python
- JavaScript/HTML
- etc

Connect your WebSocket implementation to `http://localhost:16384/`.

## Demo pages in JavaScript

#### For testing the KeyChain commands

- On this [demo page](https://arrayio.github.io/array-io-keychain/demo/) you can test all the KeyChain commands.

- [Here](https://github.com/arrayio/array-io-keychain/tree/master/docs/demo) you will find the **code** of the KeyChain demo page. It will be automatically installed together with the KeyChain.

#### For signing transactions

- [Here](https://arrayio.github.io/array-io-keychain/eth_signer/) you can try out signing Ethereum transactions with KeyChain.

- You can find an example of the code [here](https://gist.github.com/cypherpunk99/3e1314f8cc62cd675fa5c8f7bbe97923).

## Message format

Each WebSocket API message is a json serialized object containing a command with the corresponding parameters.

For example, here is a request for generating keys: 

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

For full comprehensive descriptions of the commands, acceptable parameters and values, go to the [Protocol](https://github.com/arrayio/array-io-keychain/wiki/KeyChain-Protocol). 

## WebSocket integration guide

### NodeJS integration example

The following will show the usage of websocket connections. We make use of the `wscat` application available via npm:

```
$ npm install -g wscat
```

A simple call would take the form:

```
$ wscat -c ws://127.0.0.1:16384
> { "command": "list"}
```

#### Successful Calls
The API will return a properly JSON formated response carrying the same id as the request to distinguish subsequent calls.

```json
{"result":  ..data..}
```

#### Errors

In case of an error, the resulting answer will carry an error attribute and a description in human-readable format:

```json
{"error":"Error: keyfile could not found by keyname"}
```

### JavaScript integration example

Before you proceed with the integration, you need to download and [install KeyChain](https://github.com/arrayio/array-io-keychain/wiki/Installation-guides). 

#### Test in the web

After installing KeyChain, open the browser and connect to the demo page via http://localhost:16384/. 

1. If you are using **Windows**

When the connection is established, you will see the following KeyChain page:

![prtscr](https://github.com/arrayio/array-io-keychain/blob/master/img/right_demo1.jpg)

If you click on one of the commands on the left panel, you will see its json request and response in the white boxes below:

![prtscr](https://github.com/arrayio/array-io-keychain/blob/master/img/right_demo2.jpg)

2. If you are using **MacOs**

After connecting to localhost, you will see the following page:

![img](https://github.com/arrayio/array-io-keychain/blob/master/img/websocket1.png)

Click on the tick to the left of the address bar to activate the window.

![img](https://github.com/arrayio/array-io-keychain/blob/master/img/websocket2.png)

To start working (e.g. to test the commands), you will need to create a passphrase for your key.

![img](https://github.com/arrayio/array-io-keychain/blob/master/img/websocket3.png)

Then you can send one of the commands that you can find in the [Protocol](https://github.com/arrayio/array-io-keychain/wiki/KeyChain-Protocol) to see how it works.

![img](https://github.com/arrayio/array-io-keychain/blob/master/img/websocket4.png)

If the request was successfully proccessed, you will see the result:

![img](https://github.com/arrayio/array-io-keychain/blob/master/img/websocket_res.png)

#### Test from a terminal application:

You can see if the installation was successful by going to the terminal app, opening KeyChain and trying one of the commands that you can take from the [Protocol](https://github.com/arrayio/array-io-keychain/wiki/KeyChain-Protocol):

```
c:\Users\User-1>cd "C: Program Files\WsKeychain"
c:\Program Files\WSKeychain>keychain 
{"command":"list"}
```
A successful response will take the following format:

###### Response format

**Field name**|**Type**|**Description**|**Value example**
---|---|---|---
result|`JSON array of strings`|list of key names|```"my key@47f926e22f376478","my key@e67871253c263de0","my key@e755d5b98b6ed747","my key@f9a1554e3f5e30c8"```

###### Response example

```javascript
{"result":"my key@47f926e22f376478","my key@e67871253c263de0","my key@e755d5b98b6ed747","my key@f9a1554e3f5e30c8"}
```

#### Build a page that connects to WebSocket

[Here](https://github.com/arrayio/array-io-keychain/blob/master/docs/demo/index.html) you will find an example of how to build a web-page that connects to WebSocket.

Save this to the folder  where you will be running the `websocket` command.

Open this page via localhost: `http://localhost:16384/`

----
You can find the code for the demo page and the page itself up in the [Demo pages in JavaScript](#demo-pages-in-javascript) section.
