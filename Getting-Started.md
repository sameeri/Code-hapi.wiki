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
console.log(serverProps);

```

```
npm install lodash --save
node index.js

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