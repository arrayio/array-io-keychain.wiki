# KeyChain Pipe API

**KeyChain** has an I/O stream (pipe) integration option. Interaction with **KeyChain** through pipes requires a terminal application as an input module that sends requests (STDIN) to the security layer that shows you the details of your request. When you approve the request through an interative gialogue window, the request goes back through the signing module and gives you an answer (STDOUT). 

For detailed description of the process, see How it works section in the [KeyChain Readme](https://github.com/arrayio/array-io-keychain/blob/master/README.md)

## Message format

Each WebSocket API message is a JSON serialized object containing a command with the corresponding parameters.

For full comprehensive descriptions of the commands, acceptable parameters and values, go to the [Protocol](https://github.com/arrayio/array-io-keychain/wiki/KeyChain-Protocol).

## Pipe integration guide

Before you proceed with the integration, you need to [install KeyChain](https://github.com/arrayio/array-io-keychain/wiki/Installation-guides).

When the installation is complete, you can open stream input to start sending JSON requests through STDIN - STDOUT pipes.
 
Here you will find an example of KeyChain integration using Node.js

[need Node.js request stdin]

For descriptions of all the commands and parameters, see [KeyChain API](https://github.com/arrayio/array-io-keychain/wiki/KeyChain-API).
