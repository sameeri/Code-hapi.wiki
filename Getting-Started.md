Let's get started with hapi.

```sh
mkdir hapi-love
cd hapi-love
npm init
```
Setup package.json stuff!

```sh
npm install hapi --save
```

Create an index.js/server.js file. Start coding Away!

```js
var hapi = require('hapi');
console.log(hapi);
```

First, let's observe the hapi object!

```sh
node index.js
{ Server: { [Function] super_: { [Function] super_: [Object] } } }
```

It is an object. And it has one property! `Server`, that refers to a function.

For some reason, it is Pascal cased, rather than being camel cased. 

Also in the docs, they make a `hapi` variable called `Hapi`.

So let's just use their convention.

We shall go back and fix our code using hapi's conventions.

Boom!

Next step:

Call the Server function on the Hapi instance.

```js

var Hapi = require('hapi');
console.log("Cause i'm hapi",Hapi);

var server = Hapi.Server;
console.log(server);

server();

```

Run the changed code.

```sh
node index.js
Error: Server must be instantiated using new
```

So, "Server" is a constructor function boys and girls. That's why it's capitalized. Easy, Peasy!

Let's go back to good conventions.

```js

var hapi = require('hapi');
console.log("Cause i'm hapi", hapi);

var server = new hapi.Server();
console.log(server);

```

Whoa! Soo much text just whizzed by!

Let's use lodash to understand what's available on the server.


```js

var hapi = require('hapi');
var _ = require('lodash');
console.log("Cause i'm hapi", hapi);

var server = new hapi.Server();

var serverProps = _.keys(server);
console.log('Server object properties', serverProps);

```
```
npm install lodash --save
node index.js

Server object properties

[ '_settings',
  '_caches',
  '_handlers',
  '_methods',
  '_events',
  '_dependencies',
  '_afters',
  '_heavy',
  '_mime',
  '_replier',
  '_requestor',
  '_decorations',
  '_plugins',
  '_app',
  'domain',
  '_maxListeners',
  '_sources',
  'root',
  'app',
  'connections',
  'load',
  'methods',
  'mime',
  'plugins',
  'settings',
  'version',
  'realm',
  'auth',
  'info',
  'inject',
  'listener',
  'lookup',
  'match',
  'views',
  'render' ]
```

That's great! All the Server object `instance properties` are listed out to us.
We could also have used `Object.keys` instead of the lodash keys method.
Usually, in a constructor function pattern, the methods are stored on the `prototype`.
Let's see what kind of `operations` are available on a `hapi server instance`.

```js
var hapi = require('hapi');
var _ = require('lodash');
console.log("Cause i'm hapi", hapi);

var server = new hapi.Server();

var serverPrototype = hapi.Server.prototype;
console.log('Server prototype members', serverPrototype);

```js

```sh

node index.js
Server prototype members { _createCache: [Function],
  connection: [Function],
  start: [Function],
  stop: [Function] }

```

There you go! 3 members.

Thou can `start` a server.
Thou can `stop` a server.
Thou can specify `connection` information.

Intuitively, we would specify a connection first, and then start a server.

So let's go read some docs and specify a connection and start the server.

* http://hapijs.com/api#server
* http://hapijs.com/api#serverconnectionoptions

The smallest object we need to specify would be 

```js
var connectionOptions = {port : 9000}
```

Let's just do that. Specify connection information to the server. And run the server.

```js
var hapi = require('hapi');

var server = new hapi.Server();
var connectionOptions = {port : 9001};
server.connection(connectionOptions);
server.start();

```

```sh
node index.js
```

The program keeps running! Nothing happens.
It's an indication we can go point to the browser and hit up the server. Yay!
However, we can pass a `callback` function to specify what needs to be done after the server starts.
We can just log something to indicate that the server has started, for instance.

```js
server.start(function (){
  console.log("Server has started! ", connectionOptions);
});
```

Hitting up http://localhost:9001 results in:

```json
{"statusCode":404,"error":"Not Found"}
```
Awesome! Our server is responding in some way.

This is all cool. Our final getting started code should look clean.
A good technique is to try and avoid `inline anonymous functions`.
We can create a function outside and name it `onStart`, to reflect the thing we
are doing. This would be a great help in identifying an issue inside a `callstack`.

```js
var hapi = require('hapi');

var server = new hapi.Server();
var connectionOptions = {port : 9001};
server.connection(connectionOptions);

function onStart(){
  console.log("Server has started! ", connectionOptions);
}

server.start(onStart);

```

We can go and check how `Server` is implemented in the hapi codebase.

* https://github.com/hapijs/hapi/blob/master/lib/server.js

We will continue our `pursuit of hapi-ness`.


