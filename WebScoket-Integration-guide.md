# WebSocket integration guide

## JavaScript integration

Before you proceed with the integration, you need to download and [install KeyChain](#installation-guides). 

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



## Installation guides

*Download KeyChain and run the graphic installer for Windows or MacOs. For Linux, run the commands that you find in the Linux installation guide after downloading the KeyChain package.*
#### Linux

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

#### MacOs

Follow the steps of the graphic installer. All you will need to do is choose a folder and wait until the KeyChain is successfully installed.

![Choose a folder and press "next"](https://github.com/arrayio/array-io-keychain/blob/master/img/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202018-11-23%20%D0%B2%2014.24.25.png)

![Press "Install" and wait till it is complete](https://github.com/arrayio/array-io-keychain/blob/master/img/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202018-11-23%20%D0%B2%2015.02.15.png)

###### Windows
Run the installer and follow the steps. 

After successful installation you will be returned to the web page or app you started from. The WebSocket server will be ready to work.