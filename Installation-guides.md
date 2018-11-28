# Installation guides

Download KeyChain and run the graphic installer for [Windows](#windows) or [MacOs](#macos). For [Linux](#linux), run the commands that you find in the Linux installation guide after downloading the KeyChain package.

## Linux

1. There is an official KeyChain repository that is protected with the key. To download and install KeyChain, first you need to get the key
```
$ wget -q -O - https://array.io/keychain/keychain_signing_key.pub | Sudo apt-key add -
``` 
2. [Download](https://github.com/arrayio/array-io-keychain/releases/download/0.3/keychain_linux.zip) KeyChain from our repository and install it
```
$ sudo sh -c 'echo "deb http://array.io/keychain/deb/ stable main" >> /etc/apt/sources.list.d/array.list'
$ sudo apt-get update
$ sudo apt-get install keychain
``` 

## MacOs

Download MacOs installer [here](https://github.com/arrayio/array-io-keychain/releases/download/0.4/Keychain.Installer.zip).

Follow the steps of the graphic installer. 
1. Click "next" to start installation
![text](https://github.com/arrayio/array-io-keychain/blob/master/img/keychain%20mac.png)
2. Click "Install" and wait till it is complete
![alt text](https://github.com/arrayio/array-io-keychain/blob/master/img/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202018-11-23%20%D0%B2%2015.02.15.png)

## Windows

Run the installer and follow the steps. 

1. Click "next" to prepare installation

![alt text](https://github.com/arrayio/array-io-keychain/blob/master/img/win1.png)

2. Accept the terms of the License and click "next"

![alt text](https://github.com/arrayio/array-io-keychain/blob/master/img/win2.png)

3. Choose a folder, click "next"

![alt text](https://github.com/arrayio/array-io-keychain/blob/master/img/win3.png)

4. Click "install" for installation to start

![alt text](
https://github.com/arrayio/array-io-keychain/blob/master/img/win4.png)

5. Wait until the setup is done

![alt text](https://github.com/arrayio/array-io-keychain/blob/master/img/win5.png)

After successful installation you will be returned to the web page or app you started from. The WebSocket server will be ready to work.