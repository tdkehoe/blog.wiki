#Install Node.js

Go to ```nodejs.org``` and follow the instructions.

##Check Your Version of Node

```node -v```

##Update Node

```
brew update
brew upgrade node
npm install -g npm
```

#How To Make a Node Server

A Node server has four parts:

1. Interactions, defined as variables and included with ```require```.
2. Create a server with ```createServer```, attached as a method to the ```http``` interaction.
3. Functions for handling requests.
4. Specify a port with ```listen```.

```require``` various things you need and define them as variables.

#Don't Use ```eval()```

```eval()``` translates data in and out of JSON objects. As data becomes complex ```eval()``` has translation and security problems.

```JSON.parse()``` is better.