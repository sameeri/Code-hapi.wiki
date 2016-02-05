Saibaba Vinayakaya namaha!
------- -----------------
It's a great morning! You come in. You think what can you not achieve this morning.
You are interested in the thing called `hapi`, you go to their home page and explore.
Now, you would like to test things out.
Well you start a new project. Run the commands as specified in the `hapi` docs.

```sh
$ npm init
$ npm install hapi --save-dev`
```

And the copy the code from the [hapi tutorials](http://hapijs.com/tutorials) section, into a `server.js` file, to pull off a basic server.

```js
'use strict';

const Hapi = require('hapi');

const server = new Hapi.Server();
server.connection({ port: 3000 });

server.start(() => {
    console.log('Server running at:', server.info.uri);
});
```
and you run the server.

```sh
$ node server.js
```

and `BAM`. You have these errors.

```
const Hapi = require('hapi');
^^^^^
SyntaxError: Use of const in strict mode.
    at exports.runInThisContext (vm.js:73:16)
    at Module._compile (module.js:443:25)
    at Object.Module._extensions..js (module.js:478:10)
    at Module.load (module.js:355:32)
    at Function.Module._load (module.js:310:12)
    at Function.Module.runMain (module.js:501:10)
    at startup (node.js:129:16)
    at node.js:814:3
```

You are intelligent. You think oh, there might be some `ES6` stuff going on here.

Let's quickly map it to `ES5` code.

and you translate it. line by line.

```js
'use strict';

var Hapi = require('hapi');

var server = new Hapi.Server();
server.connection({ port: 3000 });

function startServer(){
  console.log('Server running at:', server.info.uri);
}

server.start(startServer);

```

and run the server.

```sh
$ node server.js
c:\sameeri\hapi\hello-es6\node_modules\hapi\lib\index.js:5
const Server = require('./server');
^^^^^
SyntaxError: Use of const in strict mode.
    at exports.runInThisContext (vm.js:73:16)
    at Module._compile (module.js:443:25)
    at Object.Module._extensions..js (module.js:478:10)
    at Module.load (module.js:355:32)
    at Function.Module._load (module.js:310:12)
    at Module.require (module.js:365:17)
    at require (module.js:384:17)
    at Object.<anonymous> (c:\sameeri\hapi\hello-es6\server.js:3:12)
    at Module._compile (module.js:460:26)
    at Object.Module._extensions..js (module.js:478:10)

```

Boom! This time the errors are from `hapi`, the man itself.

And then comes `WTF`.

> If you install `hapi` today, you will get `v13.0.0`. This is `ES6` based. 

> You might not be able to run any code as there is a `node` version dependency.

> For hapi version > 8, node 4.0.0 or higher must be installed.

So, lets check the node version on my machine.

```sh
$ node --version
v0.12.7
```

This is the truth. And you have now a choice to make. 

* Upgrade to `node v 4.0.0`
* Use a lower version of hapi

Lets do the second as it is easy to demonstrate. `npm install` v8.

```sh
$ npm install hapi@8.0.0 --save
```

And run.

```sh
$ node server.js
Server running at: http://smarryboyina:3000
```

Good, finally!

Since the docs are update, it might be just easy to upgrade node and use ES6. Learn that new stuff. :)

